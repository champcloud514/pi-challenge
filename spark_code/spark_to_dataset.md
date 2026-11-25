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