Welcome to the bare_bcbio wiki!


    /data/usertest$ docker run -it 
    -v /data/input/:/data/input/ 
    -v /data/ops/:/data/ops/ 
    -v /home/ubuntu/GATK/GenomeAnalysisTK-3.6.tar.bz2:/home/ubuntu/GATK/GenomeAnalysisTK-3.6.tar.bz2 
    -v /reference/data/:/reference/data/ 
    -v $(pwd):$(pwd) 
    -w $(pwd) 
    -u 1001:1001 
    quay.io/wshands/bare_bcbio:latest UCSCbcbioTool.py 
    -n /data//input/SPCG-HB453_13G_normal_R1.fastq.gz 
    -n /data/input/SPCG-HB453_13G_normal_R2.fastq.gz 
    -t /data/input/SPCG-HB453_8R_tumor_R1.fastq.gz 
    -t /data/input/SPCG-HB453_8R_tumor_R2.fastq.gz 
    -g /home/ubuntu/GATK/GenomeAnalysisTK-3.6.tar.bz2 
    -b /data/ops/NGv3.bed 
    -W cancer-variant-calling 
    -o $(pwd)/final 
    -c 24 
    -d /reference/data/ 
    > out


