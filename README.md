import streamlit as st
import time

# Initialize session state variables
if "attempts" not in st.session_state:
    st.session_state.attempts = 0

if "locked" not in st.session_state:
    st.session_state.locked = False

# Dummy credentials
VALID_USERNAME = "admin"
VALID_PASSWORD = "admin123"

st.title("🔐 Login Attempt Monitor")

# Check if account is locked
if st.session_state.locked:
    st.error("Account locked due to multiple failed login attempts 🚫")
    st.write("Please contact the administrator.")
else:
    # Login form
    username = st.text_input("Username")
    password = st.text_input("Password", type="password")

    if st.button("Login"):
        if username == VALID_USERNAME and password == VALID_PASSWORD:
            st.success("Login successful ✅")
            st.session_state.attempts = 0
        else:
            st.session_state.attempts += 1
            st.warning(f"Invalid credentials ❌ Attempt {st.session_state.attempts}/3")

            # Lock account after 3 failed attempts
            if st.session_state.attempts >= 3:
                st.session_state.locked = True
                st.error("Too many failed attempts! Account locked 🔒")

# Display attempt monitor
st.subheader("📊 Login Attempt Monitor")
st.write("Failed Login Attempts:", st.session_state.attempts)
st.write("Account Status:", "Locked 🔒" if st.session_state.locked else "Active ✅")
