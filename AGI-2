import pandas as pd
import streamlit as st

st.title("Customer Manage")


data={
    "Name":["Amrender","Pankaj"],
    "Loan ID":[12047851,25663781],
    "Date":[1/11/2026,2/11/2026],
    "EMI Duration months":[3,2],
    "Model":["Iphone 11 Pro","Oppo F17"],
    "Pending Dues":[12000,0]

}
st.session_state.df=pd.DataFrame(data)

df=st.session_state.df

menu=st.sidebar.radio(
    "Choose an action:",
    ["Show All", "Search by Loan ID","Sort by Pending Dues","Add customer"]
)

if menu == "Show All":
    st.subheader("All Customers")
    st.dataframe(df, use_container_width=True)

elif menu == "Loan ID":
    st.subheader("Search by Loan ID")
    place = st.text_input("Enter Loan ID:")
    if place:
        result=df[df["Loan ID"].str.lower() == place.lower()]
        if result.empty:
            st.warning("No one Found!")
        else:
            st.dataframe(result,use_container_width=True)

elif menu=="Sort by Pending Dues":
    st.subheader(" Sorted By Pending Dues(High to Low)")
    sorted_df = df.sort_values(by="Pending Dues",ascending=False)
    st.dataframe(sorted_df, use_container_width=True)

elif menu == "Add Customer":
    st.subheader("Add New Customer")
    with st.form("add_form"):
        name = st.text_input("Name")
        duration = st.number_input("EMI Duration", min_value=0,max_value=12,step=1)
        Date = st.number_input("Date",min_value=1,max_value=31,step=1)
        pending_dues = st.text_input("Pending Dues")
        submitted = st.form_submit_button("Add Customer")

        if submitted:
            if name and duration>0:
                new_data = pd.DataFrame({
                    "Name":[name],
                    "EMI Duration":[duration],
                    "Date":[Date],
                    "Pending Dues":[pending_dues]
                })
                df=pd.concat([df,new_data],ignore_index=True)
                st.success(f"Added {name} successfully!")
                st.dataframe(df,use_container_width=True)
            else:
                st.warning("Please enter both Name and EMI Duration.") 
