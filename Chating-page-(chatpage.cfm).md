<cfscript>

//applicationStop();abort;
        // endpoint = "/ws/chat/#channel#";
        // listener = new ChatListener();
        // WebsocketServer(endpoint, listener);

    /** ensure that we have Session.username and set a default channel */
       if (!isNull(FORM.username))
       Session.username = FORM.username;

        if (structKeyExists(FORM, 'channel') ){
            param name="channel" default="default";
        }
         else{
            location( url="index.cfm");
         }


    // if (!isNull(URL.username))
    //     Session.username = URL.username;

    if (isEmpty(Session.username ?: "")){

        echo("<p>Session.username is not defined. Set it using the URL parameter username, e.g. ?username=Lucy");
        abort;
    }

    // if (isEmpty(URL.channel ?: "")){
    //     echo("<p>Channel is not defined. Set it using the URL parameter username, e.g. ?Channel=GalaxyRadio");
    //     abort;
    // }
</cfscript>

<cfoutput>
<!--- <cfsavecontent variable="js"> --->
    <!--- JavaScript follows !--->
    <script>
        var channel  = "#channel#";
        var endpoint = "/ws/chat/" + channel;
        //var protocol = (document.location.protocol == "https:") ? "wss://" : "ws://";
        var protocol = (document.location.protocol == "https:") ? "wss://" : "ws://";
        //var wschat   = new WebSocket(protocol + document.location.host + endpoint);
        var wschat = new WebSocket("ws://lucee.playground:8888" + endpoint);
        // var log = function(evt){
        //     console.log(evt.data ? JSON.parse(evt.data) : evt);
        // };


       var onopen = function onopen(evt)
    {
        var msg = evt.data ? JSON.parse(evt.data) : evt;
      //  console.log(msg);

        var ChatFrom = msg.FROM;
        var ChatMessage = msg.MESSAGE;
       

        if (ChatFrom == '<server>') {
            ChatFrom = ChatFrom + "System";
        }

        document.getElementById("ChatScreen").innerHTML = document.getElementById("ChatScreen").innerHTML  + ChatFrom + ': ' + ChatMessage + '<br>';
    }

 var onmessage = function onmessage(evt)
    {
        var msg = evt.data ? JSON.parse(evt.data) : evt;
      //  console.log(msg);
      //  console.log(msg);

        var ChatFrom = msg.FROM;
        var ChatMessage = msg.MESSAGE;
        var timeStamp = msg.TIMESTAMP;

        if (ChatFrom == '<server>') {
            ChatFrom = ChatFrom + "System";
        }
        //  sendFile();
        document.getElementById("ChatScreen").innerHTML = document.getElementById("ChatScreen").innerHTML  + ChatFrom + ': ' + ChatMessage + '<br>';
    }

    var onerror = function onerror(evt)
    {
        var msg = evt.data ? JSON.parse(evt.data) : evt;
       // console.log(msg);

        var ChatFrom = msg.FROM;
        var ChatMessage = msg.MESSAGE;

        if (ChatFrom == '<server>') {
            ChatFrom = ChatFrom + "System";
        }

        document.getElementById("ChatScreen").innerHTML = document.getElementById("ChatScreen").innerHTML + ERROR + ': ' + ChatMessage + '<br>';
    }

    var onclose = function onclose(evt)
    {
        var msg = evt.data ? JSON.parse(evt.data) : evt;
       // console.log(msg);

        var ChatFrom = msg.FROM;
        var ChatMessage = msg.MESSAGE;

        if (ChatFrom == '<server>') {
            ChatFrom = ChatFrom + "System";
        }

        document.getElementById("ChatScreen").innerHTML = document.getElementById("ChatScreen").innerHTML + ChatFrom + '(Close): ' + ChatMessage + '<br>';
    }

    wschat.onopen    = onopen;
    wschat.onmessage = onmessage;
    wschat.onerror   = onerror;
    wschat.onclose   = onclose;

    function SendMessage()
    {
        var message = document.getElementById("Message").value;
        wschat.send(message);
        document.getElementById("Message").value='';

    }

//
    setTimeout(function() {
    console.log('ok')
   // SendMessage();
           wschat.send('message');
    }, 500 );

</script>




<!--- </cfsavecontent> --->
<!--- <cfset echo(js) /> --->

<!--- <code class="block"><cfset echo(htmlCodeFormat(js))></code> --->

<form onkeypress="return event.keyCode != 13">
    <input type="Text" ID="Message" value="">
    <input type="Button" name="Submit" value="Submit" onclick="SendMessage();">
</form>
<P>


 <input type="file" id="filename" name="files[]" multiple />
 <input type="button" value="Upload" onclick="sendFile()" /> 

<HR>
<div ID="ChatScreen">
</div>

</cfoutput>