<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>System Architecture</span></h1><h2><span>1. Introduction</span></h2><p><span>FinPowerGo uses a mobile application architecture in which the Expo and React Native frontend communicates with Supabase backend services.</span></p><p><span>The architecture separates the mobile user interface, application logic, backend services and database storage.</span></p><h2><span>2. Technology Stack</span></h2>
Layer | Technology | Responsibility
-- | -- | --
Mobile frontend | React Native | Mobile user interface
Development platform | Expo | Development and application builds
Programming language | TypeScript | Application code
Navigation | Expo Router | Screen navigation
Backend services | Supabase | Authentication and database services
Database | PostgreSQL | Persistent application data
Data fetching | TanStack React Query | Server-state management
Forms | React Hook Form | Form handling
Validation | Zod | Data validation
Local storage | AsyncStorage | Local data persistence
Device integration | Expo modules | Location, printing and sharing

<h2><span>3. High-Level Architecture</span></h2><pre><code><span>+--------------------------------------+
|             FINPOWERGO USER          |
|       Sales Representative / Client  |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|          MOBILE APPLICATION          |
|                                      |
|  React Native + Expo + TypeScript    |
|                                      |
|  Dashboard | Clients | Loans         |
|  Reports   | Settings | Statements   |
|                                      |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|         APPLICATION SERVICES        |
|                                      |
|  Authentication                      |
|  Data Fetching and State Management  |
|  Form Validation                     |
|  Business Logic                      |
|  Device Integrations                 |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|             SUPABASE                 |
|                                      |
|  Authentication                      |
|  PostgreSQL Database                 |
|  PostgREST Data Access               |
|  Row Level Security                  |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|             DATA STORAGE             |
|                                      |
|  Profiles                            |
|  Clients                             |
|  Loans                               |
|  Transactions                        |
+--------------------------------------+</span></code></pre><h2><span>4. Frontend Architecture</span></h2><p><span>The frontend is developed using React Native and Expo.</span></p><p><span>TypeScript is used for application code, while Expo Router manages navigation between screens.</span></p><p><span>The application is organised into routes, reusable components, hooks and service modules.</span></p><p><span>TanStack React Query is used for server-state management, while React Hook Form and Zod support form handling and validation.</span></p><h2><span>5. Backend Architecture</span></h2><p><span>Supabase provides the backend services used by the application.</span></p><p><span>The documented backend components include:</span></p><ul><li><p><span>Supabase Authentication for user authentication.</span></p></li><li><p><span>PostgreSQL for persistent data storage.</span></p></li><li><p><span>PostgREST for database access.</span></p></li><li><p><span>Row Level Security for restricting access to records.</span></p></li></ul><h2><span>6. Data Flow</span></h2><p><span>The general data flow is:</span></p><ol start="1"><li><p><span>A user opens the FinPowerGo mobile application.</span></p></li><li><p><span>The user authenticates through the configured authentication process.</span></p></li><li><p><span>The application requests permitted information from Supabase.</span></p></li><li><p><span>Supabase applies the configured database access policies.</span></p></li><li><p><span>The application displays the permitted records.</span></p></li><li><p><span>User actions submit changes through the relevant application services.</span></p></li><li><p><span>Supabase processes the permitted database operation.</span></p></li><li><p><span>The application refreshes or updates the displayed information.</span></p></li></ol><h2><span>7. Device Integrations</span></h2><p><span>The architecture also includes integrations with device capabilities.</span></p><ul><li><p><span>Expo Location provides access to location functionality.</span></p></li><li><p><span>Expo Print supports document printing and PDF generation.</span></p></li><li><p><span>Expo Sharing supports sharing generated documents.</span></p></li><li><p><span>Expo FileSystem supports file operations.</span></p></li><li><p><span>AsyncStorage supports local data persistence.</span></p></li></ul><h2><span>8. Security Architecture</span></h2><p><span>Security is supported through authentication and database-level access controls.</span></p><p><span>The documented database design uses Row Level Security policies to restrict records according to ownership and client-linking relationships.</span></p><p><span>The policies must be enabled and tested in the actual Supabase project before the application is considered secure.</span></p><h2><span>9. Architecture Considerations</span></h2><ul><li><p><span>Keep frontend components separate from backend service logic.</span></p></li><li><p><span>Validate user input before submitting records.</span></p></li><li><p><span>Apply database access restrictions rather than relying only on frontend checks.</span></p></li><li><p><span>Avoid exposing privileged backend credentials in the mobile application.</span></p></li><li><p><span>Handle network and API failures appropriately.</span></p></li><li><p><span>Keep sensitive financial information accessible only to authorised users.</span></p></li></ul><h2><span>10. Related Documentation</span></h2><ul><li><p><span>Database Design</span></p></li><li><p><span>API Integration</span></p></li><li><p><span>Security</span></p></li><li><p><span>Installation and Setup</span></p></li><li><p><span>Testing and Quality Assurance</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>