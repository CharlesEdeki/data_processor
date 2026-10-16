# Project: Understanding Docker Volumes Through Practice

## Scenario

You are deploying a PostgreSQL database in Docker for a data engineering project. The application must retain its data even when containers are stopped, removed, or recreated. You also need a way to manage configuration files directly from your host machine.

Your task is to build this setup and demonstrate that you understand how Docker storage works.

## Requirements

Start by running PostgreSQL in a Docker container. Create a database, a table, and insert some sample records. Stop and restart the container, then remove and recreate it. Observe what happens to your data at each stage.

Next, solve the persistence problem using a **named Docker volume**. Create a volume, mount it to PostgreSQL's data directory, and repeat the process of stopping, removing, and recreating the container. Prove that your data survives, and investigate where Docker stores and manages the volume.

Finally, use a **bind mount** to make a configuration file on your host machine available inside a container. Modify the file on your host and observe the change inside the container. Then modify a file from inside the container and verify whether the change appears on your host.

## Deliverables

Document your work with the commands you executed, the results you observed, and explanations of *why* those results occurred. Include evidence that your PostgreSQL data survives container recreation when using a named volume.

Conclude with a short comparison of named volumes and bind mounts, explaining when you would choose each in a real-world data engineering project.

**Very important:** Don't just make it work. Be able to explain what Docker is doing under the hood at every stage.
