<h1>DevJam Project</h1>
<h2>Mutual Help</h2>
<h3>Created by CodeChamps:-
<pre>                Members: -          
                           Ashish Verma
                           Priyanshu Raj
                           Megha Rai
                           Vikas Singh</pre></h3>
<h4>A Very helpful website in this pandemic. </h4>

Video presentation: https://drive.google.com/drive/folders/1YpkORjdIRCY1rit47eBFUzrje4i7kihj?usp=sharing



## Development

The application uses Express, EJS and MongoDB, with routes for people requesting help, donors and volunteers.

Use an isolated local development database and test records only:

```sh
npm ci
# Set MONGO_URI in a local .env file; never commit credentials.
npm start
```

The server listens on port 8000 after connecting to MongoDB. Review additional authentication configuration before running. This is a historical pandemic-response hackathon prototype; the original presentation link is retained for context, not a claim of active deployment.
