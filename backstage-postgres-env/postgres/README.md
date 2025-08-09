# PostgreSQL Setup for Backstage

This directory contains the necessary files to set up a PostgreSQL database for the Backstage application.

## Overview

The PostgreSQL database is used as the backend for storing data related to the Backstage application. This setup includes a Dockerfile to build the PostgreSQL image and an initialization script to set up the database schema.

## Files

- **Dockerfile**: Contains instructions to build the Docker image for PostgreSQL.
- **init.sql**: SQL script to initialize the database with the required schema and data.
- **README.md**: This documentation file.

## Getting Started

To run the PostgreSQL database, you can use Docker. Follow these steps:

1. **Build the Docker Image**:
   Navigate to the `postgres` directory and run the following command:
   ```
   docker build -t backstage-postgres .
   ```

2. **Run the Docker Container**:
   After building the image, you can run the container using:
   ```
   docker run --name postgres-backstage -e POSTGRES_USER=your_user -e POSTGRES_PASSWORD=your_password -e POSTGRES_DB=your_database -p 5432:5432 backstage-postgres
   ```

   Replace `your_user`, `your_password`, and `your_database` with your desired PostgreSQL credentials.

3. **Connect Backstage to PostgreSQL**:
   Ensure that the Backstage application is configured to connect to this PostgreSQL instance by updating the `app-config.yaml` file in the Backstage directory with the appropriate database connection settings.

## Additional Configuration

For any additional configurations or customizations, refer to the PostgreSQL documentation or the Docker documentation for more details on environment variables and settings.