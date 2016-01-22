## Tropo SMS Gadget Installation Guide

The SMS gadget enables agents to send SMS messages directly from the Finesse desktop using Cisco Tropo. If you wish to store interaction history and allow supervisors to review messages, Parse.com is used to store this information in the cloud (Once cloud context is available, I will look at using it). You can store this information on a local database as well. My goal was to make this as simple to deploy as possible.

Before we begin configuring the gadget, the following items need to be completed:

1. Setup a Tropo Account (https://www.tropo.com/register)
2. Create an application and assign a phone number to it.
    * There is no cost for development accounts. In order to enable outbound SMS on the dev number, you need to open a support case with Tropo by email: support@tropo.com <support@tropo.com>. Simply request outbound to be enabled on the number you were assigned. They turned this around very fast!
    * Add the tropo.js script to your application. 
    * Copy the messaging API Key. This will be added to the gadget js files
1. Create an account on parse.com
    * Parse.com’s free tier is available if your application makes less than 30 requests per/second and you require less than 20GB of cloud storage. This gadget should fall well within these limits!
    * Create a new application from the Parse dashboard.
    * After the application has been created selected the quickstart option
        * Click on “data” → Click on “Web” → Click on “Existing Project”
        * Record the App ID and Javascript Key.
        * My gadget leverages the CDN hosted JavaScript SDK. If you wish you can also download this and host it locally.
1. Next we will modify the files to include Parse and Tropos keys that were acquired above.
    * Edit the agentTropoGadget.js and the supTropoGadget.js files and insert the appropriate keys between the “ “

      **WARNING:** Because the keys are in a .js file they are not hidden. Do NOT host these files on a public web server. If there are concerns of agents/supervisors obtaining these keys, a server side script needs to be implemented for these functions. This can be accomplished in PHP or the like.

