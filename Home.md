<h1>Welcome to the HoneyPotMiddleware wiki!</h1>

<h2>What is HoneyPotMiddleware?</h2>

The HonePotMiddleware is a Software for NodeJS Express Server to block harvesters, spammers, dictionary attackers, or comment spammers from http://www.projecthoneypot.org.

<h2>What do i need?</h2>

You need an Account on http://www.projecthoneypot.org and a working API Key.
<br>
The Node Package native-dns and of course NodeJs. (This was included in the package.json File)

<h2>How it works?</h2>

<h3>checkRequest(request, response, next)</h3>
The HoneyPotMiddleware sends the IP Address of the incomming Request to the projecthoneypot DNS Server and checks the Result. If the IP Address is listed on projecthoneypot.org the Request get a 403 Response. If not the Middleware pass through the Request. The DNS Result was saved on a White-/Blacklist for the time they was set in the Configuration (in ms).

<h3>checkIp(ip, callback)</h3>
It also sends the IP to the projecthoneypot DNS Server and fires the callback when is not listed.

<h2>The Configuration</h2>

<pre>
var cfg = {
  "apikey": "{paste your API Key here}",
  "blacklistpath": "blacklist.list",
  "whitelistpath": "whitelist.list",
  "maxtimeonlist": 60000
};
</pre>

* apikey => projecthoneypot.org API Key
* blacklistpath => Path to the Blacklistfile
* whitelistpath => Path to the Whitelistfile
* maxtimeonlist => Time in milliseconds when the entry on White-/Blacklist was removed (in this Example 10 Minutes)

<h2>Example Express</h2>

<pre>
// For Config Example look Wiki Part "The Configuration"
var mod     = require("honey-pot-middleware")(cfg);
var http    = require("http");
var express = require("express");
var app     = express(http);

// The Bad checked IPs get an 403 Response!
app.use(mod.checkRequest);

app.get("/", function (req, res) {
  res.send("Youre are checked positive!");
});

app.listen(8085, "127.0.0.1", function () {
  console.log("Server running....");
});
</pre>

<h2>Example Others</h2>

<pre>
// For Config Example look Wiki Part "The Configuration"
var mod = require("honey-pot-middleware")(cfg);

mod.checkIp("192.168.33.11", function () {
  // This Function only fires when the IP was successfully checked!
  console.log("Address is good 192.168.33.11");
});
</pre>
