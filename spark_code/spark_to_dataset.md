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

# check missing number
def safe_missing_report(df):
        """
    Missing = NULL + trimmed empty string ("") + NaN (only for numeric columns)
    Returns a Spark DF with columns: ["column", "missing_count", "missing_ratio"]
    """
    total = df.count()
    rows = []

    for field in df.schema.fields:
        c = field.name
        dt = field.dataType

        # NULL and empty string checks for all columns
        is_null = F.col(c).isNull()
        is_empty = (F.trim(F.col(c).cast("string")) == "")

        # NaN check only for float/double types
        if isinstance(dt, (DoubleType, FloatType)):
            is_nan = F.isnan(F.col(c))

        else:
            # No NaN concept for Integer/Long/Short/Decimal/String
            is_nan = F.lit(False)