## Project Architecture

![Azure Data Factory Architecture](architecture/olist-adf-architecture.svg)

The architecture follows a metadata-driven ingestion approach using a master orchestration pipeline and a reusable incremental child pipeline.

Source files are copied from the Landing container to the Bronze container only when their last modified timestamps are newer than their stored watermarks. Watermarks are updated only after successful data ingestion.
