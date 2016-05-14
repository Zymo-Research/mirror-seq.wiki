We create this small test dataset for you to test Mirror-seq quick-and-easy.

# Install Docker
Please reference the [Install Docker part in Quick Start](https://github.com/Zymo-Research/mirror-seq/wiki/Quick-Start#0---install-docker)

# Download Dataset
* Download [Read 1](https://s3.amazonaws.com/zymo-files/mirror-seq/test-dataset/test_R1.fastq.gz), [Read 2](https://s3.amazonaws.com/zymo-files/mirror-seq/test-dataset/test_R2.fastq.gz), and [Bismark index](https://s3.amazonaws.com/zymo-files/mirror-seq/indexes/control.zip) to the directory you selected.
* Unzip `control.zip` into the same directory.

# Run
* Open `terminal` if you are not already in a terminal
* Change directory to the directory with test dataset.
* Run the command. It will download the [Docker image (1GB)](https://hub.docker.com/r/zymoresearch/mirror-seq/) first and run Mirror-seq analysis tool.
``` 
export WORKSPACE=`pwd`
docker pull zymoresearch/mirror-seq
docker run -v $WORKSPACE:/workspace zymoresearch/mirror-seq -1 test_R1.fastq.gz -2 test_R2.fastq.gz -g control --bed
```

# Results
The running time is less than a minute plus downloading docker images if your image version is not the latest. Here are the expected result files:

* **Processed Fastq Files** All your Fastq files will be adapter, filled-in nucleotides, and quality trimmed.
