This plugin integrates the video conferencing feature for e-learning. It is based on an open source video conferencing tool called **BigBlueButton**. By installing this plugin, Ilias gets the core features of a web conferencing system. And these features include real-time sharing of audio, video, presentation, and screen sharing. It also lets the end users to record video sessions to watch them later.

Following picture gives a brief overview of how this plugin works internally.
<br/>
<img height="400" width="800" alt="bbb_ilias_overview" src="https://user-images.githubusercontent.com/17682891/116842277-45f87e00-abdc-11eb-90d2-1fdb7502f32d.png"> 
<br/>
- User request a feature of this plugin by using iliasGUI page(feature like start virtual class, join, record).
<img width="500" alt="start_vc" src="https://user-images.githubusercontent.com/17682891/116844896-b4d9d500-abe4-11eb-9cc8-b43043af5d29.png">
<br/>

- Ilias forwards this request to the plugin.
- Plugins generates a url, consisting of a query(request parameters) and server security salt and then sends it to **BBB** Server.
- Server responds to the plugin with a response string. 
- **BBB** plugin processes this response and sends the result back to ilias web page(reponse like redirecting url for starting or joining a virtual class).