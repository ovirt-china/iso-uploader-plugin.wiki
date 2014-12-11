|:bulb: This page is here to expose a potential architecture of the plugin.|
|---|


UI Desgin
=========

We already develop a UI with all the features we want to see in the final version of the plugin. Maybe we will have to add more features but we hope we will not remove any of those which are already present.

You can find a static design of the UI in the [first release on GitHub](https://github.com/ovirt-china/iso-uploader-plugin/releases/tag/v0.1).

![Mockup of the iso-uploader-plugin](https://raw.githubusercontent.com/ovirt-china/iso-uploader-plugin/master/Mockup/mockup-iso-uploader.png)  
<center>*Screenshot of the iso-uploader-plugin* </center>

Upload of the .iso
==================

First, the plugin is going to upload the .iso file on the server. The transfer is going to be done on the client-side with the angularjs extension [ng-flow](https://github.com/flowjs/ng-flow). This extension is based on [Flow.js](https://github.com/flowjs/flow.js). It is a JavaScript library providing multiple simultaneous, stable and resumable uploads via the HTML5 File API.

Basically, flow.js splits each file into small chunks. Then, whenever the upload of a chunk fails, uploading is retried until the procedure completes.

On the server-side, a java servlet will take care of merging the small chunks to build back the .iso files. There is already [a sample of a java servlet](https://github.com/flowjs/flow.js/tree/master/samples/java) but as it was build on a old version of flow.js we will have to develop a new one.

Secondly, the java servlet is going to have to move the .iso file to the correct location on the server for the oVirt-engine to be able to use it. In order to do so, the servlet is going to use the [ovirt-iso-uploader](http://www.ovirt.org/OVirt_engine_tools#ovirt-iso-uploader) engine tool.
