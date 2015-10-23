# Table of Contents
* [Overview](#overview)
* [Code Overview](#code-overview)
  * [chathost.html](#chathosthtml)
    * [Overview](#overview-1)
    * [Populating Links](#populating-links)
    * [Initiating Glance Cobrowse Sessions](#initiating-glance-cobrowse-sessions)
    * [Sending a Link to Chat](#sending-a-link-to-chat)
  * [config.js](#configjs)

# Overview

The integration comes with an example of how to integrate Glance Cobrowse into your web chat interface. This example uses the ININ Web Chat example _Bypass Login Form_.

[[img/customer1.png]]

The screenshot above shows the contents of chathost.html, which contains the Glance Cobrowse content and an iframe to host the chat. The iframe in the example is pointed to the _Bypass Login Form_ chat example, but would point to the production chat interface in a production environment. Alternatively, the Glance Cobrowse JavaScript can be migrated into a custom chat page to remove the dependency on iframes.

# Code Overview

## chathost.html

### Overview

* This file is the primary entry point for starting a chat
* If the querystring parameter _chatUsername_ is supplied, the chat will be auto-started with the guest's name being the passsed in username
* The available links are displayed on the right-hand side in lists for the customer to initiate a session. These links are displayed using HTML, CSS, and jQuery. The descriptions for the links are collapsed by default and will slide open (jQuery) when the customer hovers over them. 

### Populating Links

The in-page JavaScript uses the variables set in _scripts/config.js_ to populate the menu options. The options are modified by editing _scripts/config.js_ only. The _populateMenuOptions_ function shown below uses JavaScript and jQuery to inject HTML based on the contents of the configuration.

	function populateMenuOptions(listElement, options, invocationFunctionName) {
		$.each(options, function (index, value){
			// Generate element ID
			globalListIndex++;
			var elementId = 'hoverListItem' + globalListIndex;

			// Add item to list
			listElement.append('<li id="' + elementId + '"><a href="#" alt="' + value.description + '" onclick="' + invocationFunctionName + '(\'' + value.url + '\')">' + value.text + '<span class="linkHoverText">Click to launch</span></a><div class="linkDescription">' + value.description + '</div></li>');
				console.debug($('#hostLink' + index));

			// Hover in/out
			$('#' + elementId).hover(function(){
				// Mouse in
				$(this).find('.linkHoverText').css('display','inline');
				$(this).find('.linkDescription').slideDown({
					duration: 70,
					queue: false
				});
			},function(){
				// Mouse out
				$(this).find('.linkHoverText').css('display','none');
				$(this).find('.linkDescription').slideUp();
			});
		});
	}

### Initiating Glance Cobrowse Sessions

The in-page JavaScript initiates a cobrowse session in two steps using the code below. 

First, a new window is opened to the given URL, which is dependent on which link was clicked by the customer. A message is also inserted into the chat at this time to let the agent know that the customer has initiated a cobrowse session.

Second, a message is posted to the newly opened window to start the cobrowse session. This message post is delayed by 3 seconds to allow the target page to load; if the Glance scripts in the target page have not yet loaded, the session will not be started when the message is sent. The message contains the _sessionKey_ that is stored in the variable _glanceSessionKey_, which is set at the begining of the script and is passed to the _chatOrCallback.html_ page. The chat page has been modified to accept the session key and pass it as an additional attribute when the chat is started. This gets set as _webtools_glanceSessionKey_ on the interaction. The message also sends the values found in the JavaScript variables _glanceGuestName_, _glanceGuestEmail_, _glanceGuestPhone_, and _glanceGroupId_. These parameters are set in _scripts/config.js_, but may be set elsewhere to use an authenticated user's information. The _glanceGroupId_, however, should be staticly set.


	function startGlanceSession(url) {
		wnd = window.open(url, '_blank', 'location=no,menubar=0,titlebar=0,status=0,toolbar=0,height=800,width=800,top=10,left=10,scrollbars=1,resizable=1');

		sendToChat('Please join me in my Glance cobrowse session');

		var message = {
				glance_invoke: {
					func: 'showTerms',
					args: {
						sessionKey: glanceSessionKey,
						name: glanceGuestName,
						email: glanceGuestEmail,
						phone: glanceGuestPhone
					},
					groupid: glanceGroupId
				}
			};
			
		setTimeout(function() {
			console.debug('sending message');
			console.debug(message);
			wnd.postMessage(message, glanceScreenDomain);
			console.debug('message sent');
		}, 3000);
	}

### Sending a Link to Chat

The _sendToChat_ function allows a message to be sent to the chat window. This uses jQuery to access the contents of the iframe, insert text into the chat textbox, and simulate a click on the send button. This is only possible because this page dynamically loaded the iframe contents and they are on the same domain. If the chat page is on a different domain or is loaded statically, the browser will prevent this page from accessing the contents of the iframe.

	function sendToChat(message) {
		$('#chatiframe').contents().find('#inputPanel').val(message);
        setTimeout(function() { $('#chatiframe').contents().find('#sendButton').click(); }, 500);
	}

## config.js

This file contains the configuration settings for the JavaScript in _chathost.html_. 

* **glanceLinkOptions** - This is an array of objects that represent links that will allow the customer to initiate a cobrowse session. These pages must have the Glance Cobrowse script embedded in them.
  * **text** - The display name for the link
  * **description** - A message describing the contents at the URL. This message will be hidden until the customer hovers over the item.
  * **url** - The URL that will be used for the sharing session.
* **glanceGroupId** - The Glance Group ID for your Glance account.
* **glanceScreenDomain** - The authorized screen domain configured in the Glance Cobrowse settings.
* **glanceGuestName** - The display name for the customer that is sent to Glance when initiating a cobrowse session.
* **glanceGuestEmail** - The email  for the customer that is sent to Glance when initiating a cobrowse session.
* **glanceGuestPhone** - The phone number for the customer that is sent to Glance when initiating a cobrowse session.

Example configuration:

	// Define the link options here
	var glanceLinkOptions = [
			{
				"text": "Demo Page",
				"description": "A page for demoing Glance Cobrowse.",
				"url": "https://domain.com/path/to/page.html"
			},
			{
				"text": "Another Page",
				"description": "Another page that's the same as the demo page, but different.",
				"url": "https://domain.com/path/to/page2.html"
			},
			{
				"text": "Another Other Page",
				"description": "Another page that's the same as the demo page, but different.",
				"url": "https://domain.com/path/to/page3.html"
			}
		];

	// Glance settings
	var glanceGroupId = 1234;
	var glanceScreenDomain = 'https://domain.com';

	// If these variables are specified elsewhere, remove them from the config file
	var glanceGuestName = 'Website Guest';
	var glanceGuestEmail = 'fake@domain.com';
	var glanceGuestPhone = '555-555-5555';