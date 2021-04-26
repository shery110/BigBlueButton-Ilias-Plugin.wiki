- The bbb authentication in ilias is done by a 32 character `sharedSecret`, which is first generated when the `BigBlueButton` is installed on server(this key can be modified, if needed). 
- The administrator assigns this `sharedSecret` aka `Security Salt` in the configuration form of the `BigBlueButton` plugin.
- In order to initiate an action like creating a meeting or joining a meeting the api builds the query(containing user and meeting info) for that action and appends it with the sha1 sum of the `Security salt`
	- For example, for joining a meeting the following pattern is followed
<br/> <img width="700" alt="join_code" src="https://user-images.githubusercontent.com/17682891/116096431-95552080-a6a9-11eb-8712-b0050e3c4e62.png">
 
