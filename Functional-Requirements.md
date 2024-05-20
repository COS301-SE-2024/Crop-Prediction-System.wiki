## Core Requirements

### Data Collection
<ol>
    <li><strong>Uploading of data</strong>: a user should be able to upload data manually to the system.</li>
    <li><strong>Storing of data</strong>: users should be assured that their data is stored safely and securely and kept private from other users.</li>
    <li><strong>Data cleaning</strong>: data should be cleaned and maintained to be readable and accessible by internal services provided by the system (such as dashboards, ML models, etc.).</li>
    <li><strong>Data analysis</strong>: data analysis should be done in the background (i.e. server-rendered) and should be ready on demand when a user requests analysis on their data.</li>
    <li><strong>Realtime data stream</strong>: it should be possible to stream data to the users in realtime (taking into account that the implementation of sensors might serve as a possible data collection input).</li>
</ol>

### ML Model
<ol>
    <li><strong>Model training</strong>: a generic model should be trained and provided to the users from which they can train their personalized model upon that model. This will allow users to get accurate results relative to their crops.</li>
    <li><strong>Model testing</strong>: models should be tested with statistical measures to ensure that users receive the best possible model for their crops.</li>
    <li><strong>Model updating</strong>: models should be able to be updated and re-deployed to a user to ensure up-to-date data-driven results.</li>
    <li><strong>Model rollback</strong>: if the current model is deemed to be inappropriate and/or inaccurate (by testing measures), it must be able to be rolled back to a stable state.</li>
    <li><strong>Model storage</strong>: the generic model as well as personalized models should be stored safely and securely.</li>
</ol>

### User Interface
<ol>
    <li><strong>User Dashboard</strong>:</li>
</ol>

### Backend System
<ol>
    <li><strong>Database Management</strong>:</li>
    <li><strong>Model Training, Initialization, and Update calls</strong>:</li>
    <li><strong>Model Deployment Initialization</strong>:</li>
    <li><strong>Endpoint Management</strong>:</li>
</ol>

### Database Management
<ol>
    <li><strong>CRUD</strong>: All data should be able to be safely and uniformly updated across the system while ensuring security policies such as Row Level Security (RLS),</li>
    <li><strong>Storing of media</strong>: Media should be stored and linked with integrity to a respective user to ensure accurate and consistent content delivery.</li>
    <li><strong>User data</strong>: User and authentication data should be stored and linked to relative content related to them.</li>
    <li><strong>Model data</strong>: the model parameters and personalized model parameters should be stored in the database and linked to the user.</li>
</ol>

## Optional Requirements

### Real-Time Weather Data Integration
<ol>
    <li><strong>Weather API Integration</strong>:</li>
    <li><strong>Weather Data Analysis</strong>:</li>
    <li><strong>Storing of Weather Data</strong>:</li>
</ol>

### Image Recognition (leave out for now)
<ol>
    <li><strong>Image Upload</strong>:</li>
    <li><strong>Image Processing</strong>:</li>
    <li><strong>Image Analysis</strong>:</li>
</ol>

### User Accounts and Authentication
<ol>
    <li><strong>User Registration</strong>:</li>
    <li><strong>User Login</strong>:</li>
    <li><strong>User Feedback</strong>:</li>
    <li><strong>Personalized User Experience (e.g. Dashboard, Preferences)</strong>:</li>
</ol>

### Data Visualization
<ol>
    <li><strong>Data Analysis</strong>:</li>
    <li><strong>Data Visualization</strong>:</li>
    <li><strong>Data Reporting</strong>:</li>
</ol>

### Alerts and Notifications
- **User Alerts**:
- **User Notifications (e.g. via email)**:
- **User Feedback**:

## Wow-Factor Requirements

- Leave out for now