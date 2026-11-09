<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Database Design</span></h1><h2><span>1. Introduction</span></h2><p><span>FinPowerGo uses Supabase PostgreSQL as its documented database platform.</span></p><p><span>The database stores the information required to support user profiles, customer records, loans and financial transactions.</span></p><p><span>The database design also includes Row Level Security (RLS) to control access to records.</span></p><h2><span>2. Main Database Tables</span></h2><p><span>The project documentation identifies four main tables.</span></p>
Table | Purpose
-- | --
profiles | Stores user profile information associated with application accounts.
clients | Stores customer information managed through the application.
loans | Stores loan records associated with customers.
transactions | Stores financial transaction records associated with loans.

<p><span>Refer to </span><code><span>supabase/schema.sql</span></code><span> in the repository for the actual table definitions and column names.</span></p><h2><span>3. Database Relationships</span></h2><p><span>The documented data model connects users, clients, loans and transactions.</span></p><pre><code><span>+------------------+
|     profiles     |
+------------------+
         |
         | User ownership / association
         |
         v
+------------------+
|      clients     |
+------------------+
         |
         | Client relationship
         |
         v
+------------------+
|       loans      |
+------------------+
         |
         | Loan relationship
         |
         v
+------------------+
|   transactions   |
+------------------+</span></code></pre><p><span>The exact foreign-key definitions and cardinalities should be checked against </span><code><span>supabase/schema.sql</span></code><span>.</span></p><h2><span>4. Table Responsibilities</span></h2><h3><span>4.1 Profiles</span></h3><p><span>The profiles table represents application user profile information.</span></p><p><span>It supports the association between authenticated users and their application profile.</span></p><h3><span>4.2 Clients</span></h3><p><span>The clients table stores customer information.</span></p><p><span>Client records are associated with the relevant user or ownership relationship defined in the database schema.</span></p><p><span>The documented design supports archiving client records instead of permanently deleting them, helping preserve financial history.</span></p><h3><span>4.3 Loans</span></h3><p><span>The loans table stores loan information associated with clients.</span></p><p><span>Loan records are used by the application to support loan management, monitoring and statement-related functions.</span></p><h3><span>4.4 Transactions</span></h3><p><span>The transactions table stores financial transactions associated with loans.</span></p><p><span>Transaction records support repayment tracking and the display of financial activity.</span></p><h2><span>5. Database Business Logic</span></h2><p><span>The project documentation identifies database functions for operations including:</span></p><ul><li><p><span>Loan approval.</span></p></li><li><p><span>Payment processing.</span></p></li><li><p><span>Loan-status updates.</span></p></li><li><p><span>Client archiving.</span></p></li></ul><p><span>These operations are defined in the Supabase database implementation.</span></p><p><span>Refer to the SQL files in the repository for the actual function names, parameters and processing rules.</span></p><h2><span>6. Row Level Security</span></h2><p><span>Row Level Security is used to restrict access to database records.</span></p><p><span>The documented access design includes:</span></p><ul><li><p><span>Sales representatives accessing records associated with their ownership.</span></p></li><li><p><span>Client portal users receiving read-only access to their linked client information.</span></p></li><li><p><span>Restrictions based on the authenticated user's identity.</span></p></li></ul><p><span>The documented design refers to an ownership relationship using </span><code><span>owner_id</span></code><span> and a client-linking relationship using </span><code><span>clients.user_id</span></code><span>.</span></p><p><span>Actual access depends on the policies configured in Supabase.</span></p><h2><span>7. Database Setup</span></h2><p><span>The database scripts are located in the repository:</span></p><pre><code><span>supabase/
├── schema.sql
└── seed.sql</span></code></pre><h3><span>Schema</span></h3><p><code><span>schema.sql</span></code><span> contains the database structure and associated SQL definitions.</span></p><h3><span>Seed Data</span></h3><p><code><span>seed.sql</span></code><span> contains sample data intended to support development and testing.</span></p><p><span>Follow the repository README instructions when preparing the development database.</span></p><h2><span>8. Data Integrity Considerations</span></h2><ul><li><p><span>Maintain valid relationships between clients and loans.</span></p></li><li><p><span>Maintain valid relationships between loans and transactions.</span></p></li><li><p><span>Restrict access to financial records.</span></p></li><li><p><span>Avoid deleting records when doing so would damage financial history.</span></p></li><li><p><span>Validate transactions before applying them.</span></p></li><li><p><span>Preserve historical information needed for statements and reporting.</span></p></li></ul><h2><span>9. Important Implementation Note</span></h2><p><span>The application documentation describes client archiving as the preferred approach for preserving financial records.</span></p><p><span>If the project assessment requires a permanent Delete operation as part of CRUD, confirm the expected behaviour with the lecturer and document how deletion is handled safely. Do not claim that permanent deletion is implemented unless it is present in the actual application and database.</span></p><h2><span>10. Related Files</span></h2><ul><li><p><code><span>supabase/schema.sql</span></code></p></li><li><p><code><span>supabase/seed.sql</span></code></p></li><li><p><code><span>docs/03-data-model-and-rls.md</span></code></p></li></ul><p><span>These repository files are the authoritative references for the implemented database structure.</span></p></body></html><!--EndFragment-->
</body>
</html>