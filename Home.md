# Developers
## Participate in development
Should you want to install Lumière! Movies on your computer to participate in the development, NPM and Composer are required.

Once installed, you should run:
`composer update`
`npm update`

The needed libraries will be installed.

## Use webpack for development and build `/dist` folder

Webpack is used for development. A script copies all files from src/ to dist/ with `npm run build`. An automatic upload to a remote webserver is processed if using `npm run watch`. Webpack automatically minimises JS and CSS files, builds WordPress blocks, rename all vendor libraries namespaces to avoid any conflict with a third-party plugin.

In order to upload to your remote server when using the watch method, you need to create a config file named ./.env.ssh.js and put the following variables and values:

module.exports = {
	mainserver: {						/* Remote server */
		dist: 'REMOTELUMIEREPLUGINPATH',
		hostname: 'REMOTEHOSTNAME',
		port: 'REMOTEPORT',
		username: 'REMOTEUSERNAME',
		key: 'REMOTESSHFILE'},
	proxy: {						/* Local web address */
		address: 'LOCALWEBHTTPADRESS'
		},
}

## Run local tests

Tests are run using [codeception](https://codeception.com/), which is extends PHPUnit for WordPress. Tests are either run locally (local server, if you have PHP/MYSQL installed on your computer) or remotely (remote server). First you need to configure a ./.env.codeception file, filling your personal values:

TEST_REMOTE_WP_URL='HTTPMYREMOTEURL'
TEST_REMOTE_DB_DSN='mysql:host=REMOTESQLHOSTNAME;dbname=REMOTESQLDBNAME'
TEST_REMOTE_DB_NAME='REMOTESQLPASSWORD'
TEST_REMOTE_DB_HOST='REMOTESQLHOSTNAME'
TEST_REMOTE_DB_USER='REMOTEUSER'
TEST_REMOTE_DB_PASSWORD='REMOTEPASSWORD'
TEST_REMOTE_ADMIN_EMAIL='REMOTEEMAIL'

TEST_REMOTE_FTP_PATH='/MYREMOTEPATH'
TEST_REMOTE_FTP_HOST='REMOTEFTPHOST'
TEST_REMOTE_FTP_USERNAME='REMOTEUSERNAME'
TEST_REMOTE_FTP_PASSWORD='REMOTEPASSWORD'
TEST_REMOTE_FTP_SSHKEY='SSHKEYLOCALFILE'
TEST_REMOTE_FTP_PORT="MYREMOTEPORT"

TEST_LOCAL_SITE_WP_URL='HTTPMYLOCALURL'
TEST_LOCAL_DB_DSN='mysql:host=LOCALSQLHOSTNAME;dbname=LOCALSQLDBNAME'
TEST_LOCAL_DB_NAME='LOCALSQLPASSWORD'
TEST_LOCAL_DB_HOST='LOCALSQLHOSTNAME'
TEST_LOCAL_DB_USER='LOCALUSER'
TEST_LOCAL_DB_PASSWORD='LOCALPASSWORD'

Then you can run all remote tests:
`php vendor/bin/codecept run -vvv acceptanceRemote --env wpchrome`
Or run all local tests with:
`php vendor/bin/codecept run -vvv acceptanceLocal --env wpchrome`
