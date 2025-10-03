# Kafka Repository

This repository provides instructions and scripts for working with Apache Kafka locally. It does NOT include the Kafka binaries or large third-party files.

## Getting Started

1. **Download Kafka**

   - Visit the [Apache Kafka Downloads page](https://kafka.apache.org/downloads) and download the latest release (e.g., `kafka_2.13-4.1.0.tgz`).
   - Place the downloaded archive in this directory and extract it:
     ```sh
     tar -xzf kafka_2.13-4.1.0.tgz
     cd kafka_2.13-4.1.0
     ```

2. **Set Up Python Environment (Optional)**

   - Create and activate a Python virtual environment:
     ```sh
     python3 -m venv .venv
     source .venv/bin/activate
     ```
   - Install any required Python packages using `pip`.

3. **Start Kafka**
   - Follow the official Kafka documentation to start Zookeeper and Kafka server.
   - Example:
     ```sh
     bin/zookeeper-server-start.sh config/zookeeper.properties
     bin/kafka-server-start.sh config/server.properties
     ```

## Notes

- Large binaries and archives are ignored by git and not stored in this repository.
- For more details, see the [Kafka Quickstart](https://kafka.apache.org/quickstart).
