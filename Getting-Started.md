# Quick Start

To get started immediately, running the following commands from the root of this repo will install all required packages and run the project locally:
```Shell
# installs all required packages
$ npm run install

# runs frontend locally
$ npm run emulate:frontend

# runs backend locally
$ npm run emulate:backend
```

To get access to the live Firestore database, please contact the current BRH software lead for this project (their name should be listed in the `README.md` file). They will send the `service-account.json` file that contains the configurations needed to access the live database. This file should be placed in the `backend/functions` folder and should NOT be shared publicly.

# Running Locally

You can run the Next.js development server using either of the following commands:
```shell
# From the root directory
$ npm run emulate:frontend

# From /frontend
$ npm run dev
```

You can run the local firebase emulators using either of the following commands:
```shell
# From the root directory
$ npm run emulate:backend

# From /backend/functions
$ npm run emulate
```