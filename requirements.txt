import streamlit as st
import sqlite3
import pandas as pd
from datetime import datetime

# ==========================================
# 1. DATABASE CONFIGURATION & INITIALIZATION
# ==========================================
DB_NAME = "web_business_management.db"

def init_db():
    conn = sqlite3.connect(DB_NAME)
    cursor = conn.cursor()
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS products (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            hsn TEXT,
            batch_no TEXT,
            mrp REAL,
            selling_price REAL,
            stock INTEGER DEFAULT 0
        )
    """)
    conn.commit()
    conn.close()

init_db()

# ==========================================
# 2. BRAND AESTHETIC & THEMING (Andy Healthcare Green)
# ==========================================
PRIMARY_COLOR = "#008456"

st.set_page_config(
    page_title="Andy Healthcare - Portal Engine",
    page_icon="🍏",
    layout="wide"
)

# Custom branding banner injection
st.markdown(f"""
    <div style="background-color: {PRIMARY_COLOR}; padding: 15px; border-radius: 5px; margin-bottom: 25px;">
        <h2 style="color: white; margin: 0; font-family: 'Segoe UI', sans-serif;">ANDY HEALTHCARE MANAGEMENT PORTAL</h2>
        <p style="color: #e2f8f0; margin: 5px 0 0 0; font-size: 10pt;">Cloud-Based Inventory & Digital Invoicing Engine</p>
    </div>
""", unsafe_html=True)

# Persistent state management for invoicing lines
if "web_invoice_items" not in st.session_state:
    st.session_state.web_invoice_items = []

# Navigation bar routing split
tab_invoice, tab_inventory = st.tabs(["📋 DIGITAL INVOICING ENGINE", "📦 INVENTORY MANAGEMENT"])

# ==========================================
# 3. NAVIGATION TAB: INVENTORY LOGISTICS
# ==========================================
with tab_inventory:
    st.subheader("Inventory Management Profile")
    
    # Grid column inputs for adding items
    col1, col2, col3 = st.columns(3)
    col4, col5, col6 = st.columns(3)
    
    with col1: prod_name = st.text_input("Product Name:")
    with col2: hsn_code = st.text_input("HSN/SAC Code:")
    with col3: batch_no = st.text_input("Batch Number:")
    with col4: mrp_val = st.number_input("MRP Per Unit (₹):", min_value=0.0, step=1.0)
    with col5: sell_price = st.number_input("Selling Price Per Unit (₹):", min_value=0.0, step=1.0)
    with col6: stock_qty = st.number_input("Opening Stock Quantity:", min_value=0, step=1)
    
    if st.button("Save Entry Profile to Database"):
        if not prod_name or sell_price <= 0:
            st.error("Validation Break: Product Name and Selling Price fields must be complete.")
        else:
            conn = sqlite3.connect(DB_NAME)
            cursor = conn.cursor()
            cursor.execute("""
                INSERT INTO products (name, hsn, batch_no, mrp, selling_price, stock)
                VALUES (?, ?, ?, ?, ?, ?)
            """, (prod_name, hsn_code, batch_no, mrp_val, sell_price, stock_qty))
            conn.commit()
            conn.close()
            st.success(f"Success Logged: {prod_name} is now online in storage infrastructure.")
            st.rerun()

    st.markdown("---")
    st.write("#### Currently Tracked Warehouse Batches")
    
    # Display the inventory data table
    conn = sqlite3.connect(DB_NAME)
    df_inv = pd.read_sql_query("SELECT id as 'ID', name as 'Product Name', hsn as 'HSN', batch_no as 'Batch No', mrp as 'MRP', selling_price as 'Rate (₹)', stock as 'Stock Balance' FROM products", conn)
    conn.close()
    
    if not df_inv.empty:
        st.dataframe(df_inv, use_container_width=True, hide_index=True)
    else:
        st.info("Warehouse registers empty. Initialize items above.")

# ==========================================
# 4. NAVIGATION TAB: INVOICING CORE
# ==========================================
with tab_invoice:
    st.subheader("Tax Invoice Composition Canvas")
    
    col_c1, col_c2 = st.columns(2)
    with col_c1: client_title = st.text_input("Customer Name / Bill To Name:")
    with col_c2: client_addr = st.text_input("Billing Address Summary Details:")
    
    st.write("---")
    
    # Dynamic row entry mapping selectors
    col_i1, col_i2, col_i3 = st.columns([3, 1, 1])
    
    conn = sqlite3.connect(DB_NAME)
    cursor = conn.cursor()
    cursor.execute("SELECT id, name, batch_no, selling_price FROM products")
    db_items = cursor.fetchall()
    conn.close()
    
    item_options = {f"{row[1]} (Batch: {row[2]}) - ₹{row[3]}": row for row in db_items}
    
    with col_i1:
        selected_item_str = st.selectbox("Select Item File:", options=list(item_options.keys()) if item_options else ["No Inventory Records Loaded"])
    with col_i2:
        qty_input = st.number_input("Billing Quantity:", min_value=1, value=1, step=1)
    with col_i3:
        st.write("<div style='padding-top:28px;'></div>", unsafe_html=True)
        add_btn = st.button("Add Product Row")

    if add_btn and item_options:
        selected_row = item_options[selected_item_str]
        subtotal = selected_row[3] * qty_input
        
        st.session_state.web_invoice_items.append({
            "Sl": len(st.session_state.web_invoice_items) + 1,
            "Description": selected_row[1],
            "Batch": selected_row[2],
            "Qty": qty_input,
            "Rate": selected_row[3],
            "Total Amount": subtotal
        })
        st.rerun()

    # Display Active Canvas Build Grid Table
    if st.session_state.web_invoice_items:
        df_invoice = pd.DataFrame(st.session_state.web_invoice_items)
        st.dataframe(df_invoice[["Sl", "Description", "Batch", "Qty", "Rate", "Total Amount"]], use_container_width=True, hide_index=True)
        
        # Cumulative Math processing values
        gross_total = df_invoice["Total Amount"].sum()
        
        st.markdown(f"<h3 style='text-align: right; color: {PRIMARY_COLOR};'>Grand Gross Total Summary: ₹{gross_total:,.2f}</h3>", unsafe_html=True)
        
        # Bottom Footnote Warning row layout assignment
        st.markdown("""
            <div style='color: #718096; font-size: 8pt; font-weight: bold; margin: 15px 0;'>
                NOTE: MATERIALS STRICTLY FOR ANIMAL USE ONLY AND NOT FOR HUMAN CONSUMPTION.
            </div>
        """, unsafe_html=True)
        
        col_actions1, col_actions2 = st.columns([1, 5])
        with col_actions1:
            if st.button("Flush Layout Canvas"):
                st.session_state.web_invoice_items.clear()
                st.rerun()
        with col_actions2:
            if st.button("Commit and Finalize Invoice Summary"):
                st.success(f"Invoice Registered Successfully for {client_title}! Total Amount Collected: ₹{gross_total:,.2f}")
                st.session_state.web_invoice_items.clear()
