# Clickhouse Database 

### compose.yml

    services:
      clickhouse:
        image: clickhouse/clickhouse-server:latest
        container_name: clickhouse-server
        ports:
          - "8123:8123" # HTTP interface
          - "9000:9000" # Native client
          - "9009:9009" # Inter-server communication
        volumes:
          # Mount custom users configuration
          - ./users.xml:/etc/clickhouse-server/users.d/users.xml
          # Persist data
          - clickhouse_data:/var/lib/clickhouse
          # Persist logs
          - clickhouse_logs:/var/log/clickhouse-server
        ulimits:
          nofile:
            soft: 262144
            hard: 262144
        healthcheck:
          test: ["CMD", "wget", "--spider", "-q", "localhost:8123/ping"]
          interval: 10s
          timeout: 5s
          retries: 5
    
    volumes:
      clickhouse_data:
      clickhouse_logs:


### Inserting data into clickhouse 

    docker exec -ti clickhouse-server clickhouse-client 

    # See table structure 
    DESCRIBE url(
        'https://storage.googleapis.com/covid19-open-data/v3/epidemiology.csv',
        'CSVWithNames'
    );

    # view data
    SELECT *
    FROM url('https://storage.googleapis.com/covid19-open-data/v3/epidemiology.csv')
    LIMIT 100;

    # create table 
    CREATE TABLE covid19 (
    date Date,
    location_key LowCardinality(String),
    new_confirmed Int32,
    new_deceased Int32,
    new_recovered Int32,
    new_tested Int32,
    cumulative_confirmed Int32,
    cumulative_deceased Int32,
    cumulative_recovered Int32,
    cumulative_tested Int32
    )
    ENGINE = MergeTree
    ORDER BY (location_key, date);

    # Insert data 
    INSERT INTO covid19
       SELECT *
       FROM
          url(
            'https://storage.googleapis.com/covid19-open-data/v3/epidemiology.csv',
            CSVWithNames,
            'date Date,
            location_key LowCardinality(String),
            new_confirmed Int32,
            new_deceased Int32,
            new_recovered Int32,
            new_tested Int32,
            cumulative_confirmed Int32,
            cumulative_deceased Int32,
            cumulative_recovered Int32,
            cumulative_tested Int32'
        );

    # Count total records 
    SELECT formatReadableQuantity(count())
    FROM covid19;

    # Covid19 records 
    SELECT formatReadableQuantity(sum(new_confirmed))
    FROM covid19;

    
    SELECT
       AVG(new_confirmed) OVER (PARTITION BY location_key ORDER BY date ROWS BETWEEN 2 PRECEDING AND 2 FOLLOWING) AS cases_smoothed,
       new_confirmed,
       location_key,
       date
    FROM covid19;

    WITH latest_deaths_data AS
       ( SELECT location_key,
                date,
                new_deceased,
                new_confirmed,
                ROW_NUMBER() OVER (PARTITION BY location_key ORDER BY date DESC) AS rn
         FROM covid19)
    SELECT location_key,
           date,
           new_deceased,
           new_confirmed,
           rn
    FROM latest_deaths_data
    WHERE rn=1;
    
    
    SELECT
       new_confirmed - lagInFrame(new_confirmed,1) OVER (PARTITION BY location_key ORDER BY date) AS confirmed_cases_delta,
       new_confirmed,
       location_key,
       date
    FROM covid19
    WHERE location_key = 'US_DC';
    
    WITH confirmed_lag AS (
      SELECT
        *,
        lagInFrame(new_confirmed) OVER(
          PARTITION BY location_key
          ORDER BY date
        ) AS confirmed_previous_day
      FROM covid19
    ),
    confirmed_percent_change AS (
      SELECT
        *,
        COALESCE(ROUND((new_confirmed - confirmed_previous_day) / confirmed_previous_day * 100), 0) AS percent_change
      FROM confirmed_lag
    )
    SELECT
      date,
      new_confirmed,
      percent_change,
      CASE
        WHEN percent_change > 0 THEN 'increase'
        WHEN percent_change = 0 THEN 'no change'
        ELSE 'decrease'
      END AS trend
    FROM confirmed_percent_change
    WHERE location_key = 'US_DC';




