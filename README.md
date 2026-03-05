# ff
SELECT orderid, CURRENT_DATE - orderdate AS aging_days FROM sales.orders WHERE shipdate IS NULL;
