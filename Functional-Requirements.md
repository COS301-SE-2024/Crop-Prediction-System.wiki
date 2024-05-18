## Core Requirements

### Data Collection
- **Uploading of data**: a user should be able to upload data manually to the system.
- **Storing of data**: users should be assured that their data is stored safely and securely and kept private from other users.
- **Data cleaning**: data should be cleaned and maintained to be readable and accessible by internal services provided by the system (such as dashboards, ML models, etc.).
- **Data analysis**: data analysis should be done in the background (i.e. server-rendered) and should be ready on demand when a user requests analysis on their data.
- **Realtime data stream**: it should be possible to stream data to the users in realtime (taking into account that the implementation of sensors might serve as a possible data collection input).

### ML Model
- **Model training**: a generic model should be trained and provided to the users from which they can train their personalized model upon that model. This will allow users to get accurate results relative to their crops.
- **Model testing**: models should be tested with statisticial measures to ensure that users that they receive the best possible model for their crops.
- **Model updating**: models should be able to be updated and re-deployed to a user to ensure up-to-date data-driven results.
- **Model rollback**: if the current model is deemed to be inappropriate and/or inaccurate (by testing measures), it must be able to be rolled back to a stable state.
- **Model storage**: the generic model as well as personalized models should be stored safely and securely.

### User Interface
- **User Dashboard**:

### Backend System
- **Database Management**:
- **Model Training, Initialization, and Update calls**:
- **Model Deployment Initialization**:
- **Endpoint Management**:

### Database Management
- **CRUD**: All data should be able to be safely and uniformly updated across the system while ensuring security policies such as Row Level Security (RLS),
- **Storing of media**: Media should be stored and linked with integrity to a respective user to ensure accurate and consistent content delivery.
- **User data**: User and authentication data should be stored and linked to relative content related to them.
- **Model data**: the model parameters and personalized model parameters should be stored in the database and linked to the user.

## Optional Requirements

### Real-Time Weather Data Integration
- **Weather API Integration**:
- **Weather Data Analysis**:
- **Storing of Weather Data**:
### Image Recognition (leave out for now)
- **Image Upload**:
- **Image Processing**:
- **Image Analysis**:
### User Accounts and Authentication
- **User Registration**:
- **User Login**:
- **User Feedback**:
- **Personalized User Experience (e.g. Dashboard, Preferences)**:
### Data Visualization
- **Data Analysis**:
- **Data Visualization**:
- **Data Reporting**:
### Alerts and Notifications
- **User Alerts**:
- **User Notifications (e.g. via email)**:
- **User Feedback**:

## Wow-Factor Requirements

- Leave out for now