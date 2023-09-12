# How to get error details during the creation of a Cloud Hosted environemnt (CHE) from Lifecycle Services (LCS)?

If your environment is on status below, no details are shown in the LCS page, so to get more details you will need to access to you Azure portal subscription to find out what happened.

![image](https://github.com/dimontei/dimontei/assets/62382311/7feedb55-3f53-47aa-bc29-46f686df5bdd)

Navigate to your Azure Portal and under your Subscription, select the resource group option:

![image](https://github.com/dimontei/dimontei/assets/62382311/d0ba660d-e767-455b-9acb-804bdbfe17cf)


Then select the same resource group of your Environemnt Name in LCS (for each environment in LCS, a new resource group will be created in Azure with same name):

![image](https://github.com/dimontei/dimontei/assets/62382311/91721431-8664-4b80-86b0-be28e1661d13)


There you can find the Deployments field:

![image](https://github.com/dimontei/dimontei/assets/62382311/715f18ff-e924-4842-95a0-025d2ecc5373)

And you can check the Error details:

![image](https://github.com/dimontei/dimontei/assets/62382311/fc198930-5b4d-4d57-bf81-a997d73d200d)





