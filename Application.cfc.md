component {

    this.name = "websocket_chat";
    this.datasource = "clearcincomgis";
   // this.s3.accessKeyId = "";
  //this.s3.awsSecretKey = "";

    function onApplicationStart(){
    	// applicationStop();abort;

    	 var endpoint = "/ws/chat/{channel}";
  		 var listener = new ChatListener();
	     WebsocketServer(endpoint, listener);

    }
}



