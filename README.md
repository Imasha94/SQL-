Data Warehouse and Analytics Project
sql-data-warehouse-project/
├── 00\\\_setup/               the setup guide, and the one-click Docker start for Mac
├── 01\\\_datasets/            the six source files the project loads
│   ├── source\\\_crm/         three files from the CRM system
│   └── source\\\_erp/         three files from the ERP system
├── 02\\\_docs/                the requirements, the diagrams and the notes
├── 03\\\_scripts/             the project scripts, in the order of the videos
│   ├── init\\\_database.sql   creates the database: run it first
│   ├── bronze/             loads the raw files
│   ├── silver/             cleans and prepares the data
│   └── gold/               builds the tables for analysis
└── 04\\\_tests/               checks the quality of the silver and gold data


