# Put all dataframe in a dictionary
dataframe = {
    "orders":df_orders,
    "customers":df_customers,
    "sellers":df_sellers,
    "products":df_products,
    "product_category":df_product_category,
    "order_items":df_order_items,
    "order_payments":df_order_payments,
    "order_reviews":df_order_reviews,
    "geolocation":df_geolocation
}

for name,df in dataframe.items():
    print(f"\n======{name.upper()}")
    df.printSchema()

# check for duplicates
dataframe = {
    "orders":(df_orders,["orders_id"])
    "customers":(df_customers,["customers_id"]),
    "sellers":(df_sellers,["sellers_id"]),
    "products":(df_products,["products_id"]),
    "product_category":(df_categories,["product_category_name"]),
    "orders_items":(df_items,["orders_id","order_item_id"]),
    "order_payments":(df_payments,["order_id,"payment_sequential"]),
    "order_reviews":(df_reviews,["review_id",])
}

# simple duplicate check
for name, (df,keys) in dataframes.items():
    total = df.count()
    distinct = df.select(*keys).distinct().count()
    print(f"{name.upper()}: total = {total}, distinct = {distinct}, duplicates = {total - distinct}")