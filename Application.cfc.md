component {

    this.name = "websocket_chat";
    this.datasource = "clearcincomgis";
   // this.s3.accessKeyId = "AKIAJMUITZFCWUWTMNWA";
  //this.s3.awsSecretKey = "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";

    function onApplicationStart(){
    	// applicationStop();abort;

    	 var endpoint = "/ws/chat/{channel}";
  		 var listener = new ChatListener();
	     WebsocketServer(endpoint, listener);

    }
}



