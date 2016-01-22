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

    ![Insert your API Keys](http://me.bmcallister.com/gadgetimages/apikeys.jpg)

      **WARNING:** Because the keys are in a .js file they are not hidden. Do NOT host these files on a public web server. If there are concerns of agents/supervisors obtaining these keys, a server side script needs to be implemented for these functions. This can be accomplished in PHP or the like.
    
    * The gadgets can be deployed to Finesse’s 3rd party gadgets or on a local web server. I typically run all my gadgets on a separate web server. I find it easier to manage them.
    * Gadgets load multiple JavaScript files when they initialize. The Gadgets are expecting the following to be in their directory:
        * jquery-1.9.1.min.js
        * finesse-10.5.1.js
        * bootstrap.min.css 
        * bootstrap.min.js
    
    If you choose to store these files elsewhere, update the paths in the agentTropoGadget.xml and supTropoGadget.xml.
    ![](http://me.bmcallister.com/gadgetimages/libraries.jpg)

1. Finally, update your finesse layout to include your new gadgets! 
    * Navigate to Cisco Finesse Administration: https://<hostname or ip>:8445/cfadmin/
    * Select the Team Resources tab and then select the team that you want to add this gadget to
    * I like to copy the desktop layout XML from the text window into a text editor to modify. Once I am done making changes I copy and paste it back into the text window. Add the following to the agents layout:

    ![](http://me.bmcallister.com/gadgetimages/finesse-layout2.jpg)
    
    Add the following to the supervisor layout:

    ![](http://me.bmcallister.com/gadgetimages/finesse-layout1.jpg)

1. Log into finesse as your agent and supervisor to test it out!

**NOTE:** Finesse caches the gadgets when they are loaded. If changes are made to the xml or js files, the cache needs to be cleared manually if you want to see the changes right away. Otherwise it takes ~24 hours. To clear the cache, format the URL as follows when loading the finesse desktop: https://<hostname or IP>:8445/desktop/container/?nocache or restart the tomcat web service.