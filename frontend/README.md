# The project
This project features the frontend portion for a website made for users to interact and get general information of the archeological site at Skálholt.

# Gettting started

## preperations

This project requires node/npm to run correctly.

Install the frontend dependencies with `npm ci`.

Styles are compiled with Dart Sass (`sass`), not the unsupported native
`node-sass` package. Create React App 5 uses Webpack 5 to support modern Node.js
without enabling legacy OpenSSL algorithms.

In order to connect this part to a backend api you will have to add the URI for it in a .env file:
`REACT_APP_API_URL=BackendURI`

## Vercel deployment

Set the Vercel project's **Root Directory** to `frontend` and **Node.js Version**
to `24.x`. Use `npm ci` as the **Install Command**. The included `vercel.json`
sets the build command to `CI=false npm run build`, serves the `build`
directory, and rewrites client-side routes to `index.html`. This keeps existing
lint warnings visible without treating them as deployment errors.

Set `REACT_APP_API_URL` to the public HTTPS URL of the separately deployed
backend in Vercel's environment variables before deploying. The backend must
allow requests from the frontend's Vercel domain through its CORS configuration.
Redeploy after changing environment variables because they are embedded at
build time.

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.\
You will also see any lint errors in the console.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can’t go back!**

If you aren’t satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you’re on your own.

You don’t have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn’t feel obligated to use this feature. However we understand that this tool wouldn’t be useful if you couldn’t customize it when you are ready for it.

