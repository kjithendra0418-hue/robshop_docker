FROM mongo:5
COPY *.js /docker-entrypoint-initdb.d/
# The above line copies all JavaScript files from the current directory to the MongoDB initialization directory inside the container. When the MongoDB container starts, it will execute any JavaScript files in this directory to set up the database with the necessary collections and data.
