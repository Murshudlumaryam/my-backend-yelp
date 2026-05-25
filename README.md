# Welcome to My Backend Yelp

## Task

The goal of this project was to take an existing ReactJS application — a Yelp-like platform — and deploy it to the cloud using AWS Amplify. The application relies on GraphQL for its data layer and requires authentication to be properly configured. The main challenge was getting all the moving pieces (Amplify hosting, GraphQL API via AppSync, and Cognito-based auth) wired together correctly so the app could run in a production environment without any local dependencies.

## Description

The application was built with React and TypeScript, using AWS Amplify as the backbone for both hosting and backend services. Here is how the problem was approached:

- Reviewed the existing codebase and the `.graphqlconfig.yml` to understand how the GraphQL schema and codegen were configured.
- Set up an AWS Amplify project, linking it to the existing AppSync API (`RestaurantAPI`) using the provided `graphQLApiId`.
- Configured Amazon Cognito for user authentication, integrating it with `aws-amplify-react` components already present in the source.
- Connected the GitHub repository to AWS Amplify Hosting, which automatically picks up the `amplify.yml` build configuration (`npm ci` → `npm run build` → serve from `build/`).
- Made minor adjustments to the source code where needed to ensure compatibility with the deployed environment.
- The application is now fully hosted and accessible at the live URL below.

## Sample Restaurants

The following restaurants were added to the database as sample entries during testing:

| # | Name | Description | City |
|---|------|-------------|------|
| 1 | McDonalds | Fast food restaurant | Baku |
| 2 | Firuza Restaurant | Azerbaijani restaurant | Baku |
| 3 | Mado | Turkish restaurant and cafe | Baku |

## Live Demo

The application is deployed and accessible at: https://dev.d1pjooj82cwedi.amplifyapp.com

## Installation

Clone the repository and install dependencies:

```bash
git clone <repository-url>
cd my_yield
npm install
```

Make sure you have the AWS Amplify CLI installed and configured:

```bash
npm install -g @aws-amplify/cli
amplify configure
amplify init
amplify push
```

## Usage

To run the application locally:

```bash
npm start
```

The app will be available at `http://localhost:3000`.

To create a production build:

```bash
npm run build
```

The output will be placed in the `build/` directory, which is what Amplify Hosting serves.

To run tests:

```bash
npm test
```

---

### The Core Team
murshudl_m

<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt="Qwasar SV -- Software Engineering School's Logo" src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
