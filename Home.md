# Welcome to the reelnn wiki!
This wiki aims to provide better documentation about installation and deployment of reelnn and reelnn-backend.

# reelnn-backend
## 🛠️ Deployment
### 1. Config Setup
- **Clone the repository**
   ```bash
   git clone https://github.com/rafsanbasunia/reelnn-backend.git
   ```
-  Open `config.py` in a text editor.
-  Fill all the mandatory variables.
-  Save the file

### 2. Deployment
#### 2.1 Local Deployment
- Create a virtual environment using venv. [[How to?](https://chatgpt.com/share/683617aa-b114-8001-b539-4c6db2eaceca)](https://chatgpt.com/share/683617aa-b114-8001-b539-4c6db2eaceca)
- **Install dependencies** in your virtual environment.
   ```bash
   pip install -r requirements.txt
   ```
- **Run the application**
   ```bash
   python app.py
   ```

#### 2.2 Heroku Deployment
***

- **Prerequisites**
  - Heroku CLI installed on your machine. [Download here](https://devcenter.heroku.com/articles/heroku-cli)
  - Git installed and configured
  - Heroku account created

- **Login to Heroku**
   ```bash
   heroku login
   ```

- **Create a new Heroku app**
   ```bash
   heroku create -a your-app-name
   ```
   Replace `your-app-name` with your desired application name.

- Initalize git
   ```bash
   git init
   ```
- Connect the git with your app.
   ```bash
   heroku git:remote -a appname
   ```

- **Deploy to Heroku**
   ```bash
   git add .
   git commit -m "Deploy to Heroku"
   git push heroku main
   ```
- After a successful deploy, you should see bot started message in your logs channel. 

- Use the `Open App` button in your heroku app to open the app in your browser. Copy the link. This is the value of `BACKEND_URL` variable of your frontend.

# reelnn (frontend)

## 🛠️ Deployment

### 1. Prerequisites

To use reelnn you have to deploy [reelnn-backend](https://github.com/rafsanbasunia/reelnn-backend/) first. After you've successfully deployed your backend and you've the `BACKEND_URL`, then goto step 2.

### 2. Deployment
#### 2.1 🌐 Deploy Using Vercel
* Fork this repository.
* Create an account or Login in [Vercel](https://vercel.com). Connect your github account and import your forked repository.
* Add the following environment varriables:
- Mandatory variables:
`BACKEND_URL` = The url of your backend without the `/` at the end. Ex. `https://backend-abcd123.herokuapp.com`

`SITE_SECRET` = Use the same SITE_SECRET you used to deploy backend.
 
`NEXT_PUBLIC_TELEGRAM_BOT_NAME` = Your Telegram Bot username which will forward the files to the users

`NEXT_PUBLIC_SITE_NAME` = Your Site Name


- Optional variables:

`NEXT_PUBLIC_FOOTER_DESC` = Site Footer Description

`NEXT_PUBLIC_FOOTER_CONTACT` = Contact Info

`SHORTENER_API_KEY` = Api key if you want to use your shortner

`SHORTENER_API_URL` = Api url if you want to use your shortner

- After adding all the variables, click deploy.


#### 2.2 Local Deployment Guide
coming soon ...