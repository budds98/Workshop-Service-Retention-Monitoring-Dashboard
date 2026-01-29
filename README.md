# Retention-Decay-Across-TCare-Lifecycle
This analysis examines customer retention behavior across the T-Care lifecycle for an automotive aftersales program, using service-stage progression (1st/1k to 7th/60k) rather than calendar time to ensure insights are behavior-driven. Below are the end-to-end project technical details:

1. Unit entry data from each branch workshop is downloaded from the Dealer Management System. The data is then cleaned using Power Query in Microsoft Excel, including date standardization, removal of unnecessary rows and columns, and merging all files into a single dataset called revenue_gr.

2. The revenue_gr dataset is further processed using Python. In this step, unit entries categorized as SBE (periodical service) are separated, service kilometers are standardized to determine the service level, and a new dataset called sbe_df is generated.
   
   ![Alt text atau deskripsi gambar](https://github.com/budds98/Workshop-Service-Retention-Monitoring-Dashboard/blob/main/python-01.jpg)
 
4. Since the dataset is large, all cleaned data is loaded into a PostgreSQL database using Python for efficient storage and data management.
   
   ![Alt text atau deskripsi gambar](https://github.com/budds98/Workshop-Service-Retention-Monitoring-Dashboard/blob/main/python-02.jpg)

6. For data visualization and analysis, PostgreSQL is connected to Power BI to build dashboards that analyze key workshop business metrics.
   
   ![Alt text atau deskripsi gambar](https://github.com/budds98/Workshop-Service-Retention-Monitoring-Dashboard/blob/main/power-bi.jpg)
