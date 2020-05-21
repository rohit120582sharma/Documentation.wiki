## Create a "Dockerfile" file in the project
```
FROM node:alpine

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "run", "start"]
```

<br />







## Create a "docker-compose.yml" file to build an image in the project
```
version: '3'
services:
	my-mongo:
		image: mongo
		volumes:
			- mongo-data:/data/db
		expose:
			- '27017'
	app:
		container_name: docker-node-app
		restart: always
		build:
			context: .
			dockerfile: Dockerfile
		ports:
			- '3000:3000'
		links:
			- my-mongo
		depends_on:
			- my-mongo
		environment:
			- CHOKIDAR_USEPOLLING=true
			- MONGO_URL=mongodb://my-mongo/<db-name>
volumes:
	mongo-data:
```

<br />







## Run the app
```bash
$ docker-compose up --build
```

Then you can hit [http://localhost:3000](http://localhost:3000) in your browser.




