After the successful installation, the plugin provides a configuration form, which give options to the **Administrator** to provide BigBlueButton server urls(private and public) and server salt key to establish communication between **Ilias** and your **local BigBlueButton** server.
Following steps will guide how and what information is needed to link ilias with **BigBlueButton**
<br/>
<br/>
- Go to plugin configuration form by selecting configure option from plugin action menu
<br/><img src="https://user-images.githubusercontent.com/17682891/116084276-e8c17180-a69d-11eb-8987-2f4611381d6b.png" width="200"><br/>
- Now enter the following information to link the BigBlueButton server with Ilias installation
	- public and private server URL : {PROTOCOL}://{SERVER_ADDRESS}{:PORT}/{BBB_SUBPATH}/. Where
		- {PROTOCOL}: http or https
		- {SERVER_ADDRESS}: The Server adress
		- {:PORT}: the port Eg.: 9003
		- {BBB_SUBPATH}: The subpath of BBB Server. Eg.: /bigbluebutton/
		- E.g: https://my.bbb-server.com:9003/bigbluebutton
	- BBB security salt
<img src ="https://user-images.githubusercontent.com/17682891/116088943-a3537300-a6a2-11eb-82f7-61f3753f7f69.png" width="700"/> 