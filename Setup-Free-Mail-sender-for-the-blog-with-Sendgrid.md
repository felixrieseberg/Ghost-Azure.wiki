#### Step 1 - Sign up for Sendgrid   
Go into portal.azure.com and search for Sendgrid

![1](https://i.imgur.com/npPAVqa.png)

Click Add and then follow the instructions. Choose the Free plan (25,000 emails should do you)

To access your Sendgrid account after this, you need to use the Azure portal and click the Manage button.  
(Ok you don't NEED to but it's much easier)  

![2](https://i.imgur.com/OTR12gv.png)


#### Step 2 - Get an ApiKey at Send Grid

Once you get into SendGrid, go down to Settings > Api Key and then click the big "Create Api Key" at top right
![3](https://i.imgur.com/QFqPNg7.png)


Chose "Restricted Access" and ONLY enable "Mail Send". It's all it needs.  
![4](https://i.imgur.com/p8UyCYV.png)

Copy that API key somewhere safe for part 3. Once it's gone, it's gone and you need to redo it.



#### Step 3 - put the settings into Application settings 


Go to Application Settings 

![2](https://i.imgur.com/4xgESFl.png)

and fill/add these fields in, using your apikey as the password

![3](https://i.imgur.com/nUCYhcs.png)



You should now be able to go to yourblog.com/ghost labs and send a test email
