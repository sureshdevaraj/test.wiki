SandBox:

C:\Users\Administrator\.npmrc

strict-ssl=false
registry=http://registry.npmjs.org/
proxy=http://kasinpr:Mkpra%401989@proxy.ebiz.verizon.com:80/
http-proxy=http://kasinpr:Mkpra@1989@proxy.ebiz.verizon.com:8080
https-proxy=http://kasinpr:Mkpra%401989@proxy.ebiz.verizon.com:8080/

Visual Studio Community 2015 with update3
Git visualStudio Extension
NodeJS tools for visualstudio
Microsoft Bot channel Emulator 3.0
Azure node JS Template
NodeJS
IIsNode
URL Rewrite Module
JSON Viewer
Fiddler

URLS:
var builder = require('botbuilder');
var restify = require("restify");

var connector = new builder.ChatConnector({
    "appId": process.env.MICROSOFT_APP_ID,
    "appPassword": process.env.MICROSOFT_APP_PASSWORD
});
//Setting up Restify Server.
var server = restify.createServer();
server.listen(process.env.port || process.env.PORT || 3978, function () {
    console.log("%s listening to %s", server.name, server.url);
});
var bot = new builder.UniversalBot(connector);
server.post("/api/messages", connector.listen());

//Bots Dialogs...
bot.dialog('/', [


http://www.c-sharpcorner.com/article/creating-a-simple-bot-application-using-microsoft-bot-framew/

http://www.c-sharpcorner.com/article/creating-a-simple-bot-application-using-microsoft-bot-framew/
http://www.c-sharpcorner.com/article/microsoft-bot-framework-and-node-js-part-two/


https://docs.botframework.com/en-us/node/builder/overview/
https://blogs.msdn.microsoft.com/sarahsays/2015/08/31/building-your-first-node-js-app-and-publishing-to-azure/
https://docs.botframework.com/en-us/tools/bot-framework-emulator/


https://github.com/sureshdevaraj/VerizonEnt


https://blogs.msdn.microsoft.com/sarahsays/2016/06/01/microsoft-bot-framework-part-2/
https://blogs.msdn.microsoft.com/sarahsays/2016/06/01/microsoft-bot-framework-part-1/

https://dev.botframework.com/bots?id=VzEntTest

Get your App ID and password from the Developer Portal
https://docs.botframework.com/en-us/support/upgrade-to-v3/

https://ngrok.com/


<iframe src='https://webchat.botframework.com/embed/VzEntTest?s=YOUR_SECRET_HERE'></iframe>

CJbryGoeTBM.cwA.URI.Sbba49vVAD6JcnS0RlHHqXhBuzgRofx35l1MdF_Hiac


Create Project TypScript Node.Js Azure
goto node command prompt : 
npm install --save botbuilder
npm install --save restify
npm install --save node-rest-client

sudo npm update npm -g


https://docs.botframework.com/en-us/csharp/builder/sdkreference/forms.html#annotatedSandwich
https://docs.botframework.com/en-us/csharp/builder/sdkreference/forms.html
https://docs.botframework.com/en-us/csharp/builder/sdkreference/forms.html
https://docs.botframework.com/en-us/csharp/builder/sdkreference/forms.html
https://docs.botframework.com/en-us/csharp/builder/sdkreference/de/d9d/class_microsoft_1_1_bot_1_1_builder_1_1_form_flow_1_1_form_builder.html
https://docs.botframework.com/en-us/csharp/builder/sdkreference/de/d9d/class_microsoft_1_1_bot_1_1_builder_1_1_form_flow_1_1_form_builder.html
https://docs.botframework.com/en-us/csharp/builder/sdkreference/de/d9d/class_microsoft_1_1_bot_1_1_builder_1_1_form_flow_1_1_form_builder.html

https://www.luis.ai/Help/
http://anthonychu.ca/post/bot-framework-luis-node-luisdialog/
http://www.c-sharpcorner.com/article/an-interactive-bot-application-with-luis-using-microsoft-bot/

https://docs.botframework.com/en-us/csharp/builder/sdkreference/gettingstarted.html



http://binarieslid.com/Creating_ASPNET_BOT_using_Microsoft_bot_framework.aspx
http://binarieslid.com/Creating_ASPNET_BOT_using_Microsoft_bot_framework.aspx
http://binarieslid.com/Creating_ASPNET_BOT_using_Microsoft_bot_framework.aspx
http://binarieslid.com/Creating_ASPNET_BOT_using_Microsoft_bot_framework.aspx
http://binarieslid.com/Creating_ASPNET_BOT_using_Microsoft_bot_framework.aspx
http://binarieslid.com/Creating_ASPNET_BOT_using_Microsoft_bot_framework.aspx

https://docs.botframework.com/en-us/node/builder/whats-new/

