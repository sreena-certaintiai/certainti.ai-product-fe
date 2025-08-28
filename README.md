# Instructions to run with Docker

## (All Bash Commands below are to be executed from inside the directory as the paths are set according to that.)

## 1. Switch into the directory of this repo
```bash
cd certainti.ai-product-fe
```

## 2. Copy respective .env and nginx.conf based on the environment
## Example: To prepare for production
### Copy the prod_nginx.conf and overwrite into the nginx.conf file
```bash
cp prod_nginx.conf nginx.conf
```
### Edit the .env file and uncomment the respective variables under the comment '# Production'
```bash
vim .env
```
### Alternately if there is an envs folder above this directory and there is a fe_env_file then use that to overwrite the .env file in the current directory
```bash
cp ../envs/fe_env_file .env
```

## 3. Build the docker image using 'fe' as the repo and for the tag use the branch name here 'release-1.4'
```bash
docker build -t fe:release-1.4 .
```

## 4. Remove any existing containers with same name or same port if running
### Use below command to check if any running on the port
```bash
docker ps -a
```
### Command to stop and remove the container (Example to remove a container running with the name FE)
```bash
docker stop FE && docker rm FE
```

## 5. Start a new container using our built image (If there was any old image with same tag it will automatically be over written)
```bash
docker run -d --name FE --env-file .env -p 8080:80 -v /etc/letsencrypt:/etc/letsencrypt:ro --restart unless-stopped fe:release-1.4
```

# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
