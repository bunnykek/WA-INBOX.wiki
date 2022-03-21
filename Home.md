Procedures for getting all required tokens
# 1. Getting Gmail tokens.
## Generate credentials.json
Go to https://console.cloud.google.com/ and create a new project.   
Then go to API & Services > Library   
Search for Gmail API and enable it.   

API & Services > OAuth consent screen > External > Create
1. In App information only fill App name, User supported email and Developer contact info.
1. In Scopes and other tabs just click on save and continue.
1. Then click on Publish APP.

API & Services > Credentials > Create Credentials > OAuth client ID
1. Application type = Web Application
1. Authorized redirect URIs add : https://localhost then create.
1. OAuth client created > Download JSON (This is called credentials.json)

## Generate refresh token
There are two methods for this, 
     
**First one**, most easy one is simply using https://replit.com/@bunnybad/Generate-Gmail-Token. Click on run and simply paste the whole contents of credentials.json file.
Open the prompted link in browser, Now you will see an `Google hasn’t verified this app` warn, Just click on Advanced and Allow it.
and allow all the permissions.   
Now you will see an error page in browser, but don't worry, all we need is the code from that page url.     
The url will look like:       
[https://localhost/?code=`4/AAAAAAAAAAAAAAAAAAAAAAA`&scope=https://www.googleapis.com/auth/gmail.readonly]    
Get that highlighted code part and paste in the terminal.
  
**Second method** in doing git clone of this repo. And executing `npm install` then `node Generate-Gmail-Token.js` in terminal.

now save the refresh_token somewhere securely.

# 2. Getting WhatsApp web token
Again there are two ways,  
**First one**, most simple one, login to https://web.whatsapp.com/ in a computer. Open browser console (ctrl+shift+I) and paste the below code (Credits goes to @tuhinpal)
```
const WhatsBlob = document.createElement("a");
WhatsBlob.href = URL.createObjectURL(new Blob([JSON.stringify({
    WABrowserId: localStorage.getItem("WABrowserId"),
    WASecretBundle: localStorage.getItem("WASecretBundle"),
    WAToken1: localStorage.getItem("WAToken1"),
    WAToken2: localStorage.getItem("WAToken2")
})], { type: 'application/json' }));
WhatsBlob.download = "session.json";
document.body.appendChild(WhatsBlob);
WhatsBlob.dispatchEvent(
    new MouseEvent('click', {
        bubbles: true,
        cancelable: true,
        view: window
    })
);
```     
**Second method** is by simply cloning the repo and running `node Generate-WA-Token.js `          

# 3. MongoDB URL
Now you need MongoDB, You can create it for free. Follow these steps (Credits goes to @tuhinpal)    
1. Open https://cloud.mongodb.com
1. Click the Try MongoDB Cloud Now Button
1. Now you can Fill the Form or Sign Up with Google
1. After Successfully Signed Up Type any Organization Name, Project Name and select any preferred language and click Continue
1. You can see a Pricing Page select Free and click Create a Cluster
1. Select AWS North America or Europe server only because Heroku's server is also located there and click Create Cluster
1. Now you will see a cluster is creating
1. click Network Access in Sidebar & click Add IP Address
1. Now click ALLOW ACCESS FROM ANYWHERE and Confirm that
1. click Database Access in Sidebar & click Add New Database User
1. Now in Password Authentication Method type any Username and a Password and click Add User
1. click Clusters in Sidebar & click connect & Select Connect your application
1. Now you will see an URL containing mongodb+srv:// Copy that and replace < password > with Your Previously chosen password (If you used any special character in password you have to url encode the password)