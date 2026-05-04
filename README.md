# BI for databases 


### compose.yml 

    services:
      metabase-db:
        image: postgres:16
        environment:
          POSTGRES_DB: metabase
          POSTGRES_USER: metabase
          POSTGRES_PASSWORD: ${PGPASSWORD}
        volumes:
          - metabase_db_data:/var/lib/postgresql/data # Where Postgres stores its data files
    
      metabase:
        image:  metabase/metabase:v0.60.3.x
        depends_on:
          - metabase-db   # Ensures Metabase starts after the Postgres container
        environment:
          # Points Metabase to the Postgres app DB above
          MB_DB_TYPE: postgres
          MB_DB_DBNAME: metabase
          MB_DB_HOST: metabase-db
          MB_DB_PORT: 5432
          MB_DB_USER: metabase
          MB_DB_PASS: ${PGPASSWORD}
        ports:
          - "3000:3000"
    
    volumes:
      metabase_db_data:
    
    
### .env 
 
    root@docker3:~/metabase# cat .env
    PGPASSWORD=change_me
