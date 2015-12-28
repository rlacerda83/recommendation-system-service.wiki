- Leave your .env file like this:
    ```
    APP_ENV=local
    APP_DEBUG=true
    APP_KEY=key_with_32_characters
    
    APP_LOCALE=en
    APP_FALLBACK_LOCALE=en
    
    DB_CONNECTION=mysql
    DB_HOST=your_host
    DB_PORT=3306
    DB_DATABASE=your_database
    DB_USERNAME=your_username
    DB_PASSWORD=you_password
    
    CACHE_DRIVER=memcached
    SESSION_DRIVER=cookie
    QUEUE_DRIVER=database

    # GREMLIN CONNECTION
    GREMLIN_HOST=localhost
    GREMLIN_PORT=8182
    GREMLIN_GRAPH=graph
    GREMLIN_USERNAME=
    GREMLIN_PASSWORD=,
    GREMLIN_SSL=false
    
    # API CONFIGURATION
    API_VENDOR=app
    API_PREFIX=api
    API_VERSION=v1
    API_NAME=Recommendation service
    API_CONDITIONAL_REQUEST=false
    API_STRICT=false
    API_DEFAULT_FORMAT=json
    API_DEBUG=false
    ```
- Titan graph database

    You will need the Titan graph database.

    I'm currently using Titan 1.0.0, please download this link: [Titan download](http://s3.thinkaurelius.com/downloads/titan/titan-1.0.0-hadoop1.zip).

    To run the service is very simple, just unzip the the file and run the titan.sh file with the start option in your terminal. 
    ```
    ./bin/titan.sh start    
    ```

    The default setting is perfect to work with this package.

    If all went well, you should see something like this on your console:

    ```
    Forking Cassandra...
    Running `nodetool statusthrift`.. OK (returned exit status 0 and printed string "running").
    Forking Elasticsearch...
    Connecting to Elasticsearch (127.0.0.1:9300)... OK (connected to 127.0.0.1:9300).
    Forking Gremlin-Server...
    Connecting to Gremlin-Server (127.0.0.1:8182)... OK (connected to 127.0.0.1:8182).
    Run gremlin.sh to connect.
    ```

[← Installation](https://github.com/rlacerda83/recommendation-system-service/wiki/Installation) | [Generic Calls →](https://github.com/rlacerda83/recommendation-system-service/wiki/Generic Calls)