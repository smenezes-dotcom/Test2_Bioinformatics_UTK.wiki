To navigate to the desired directory, after I logged to my sphinx, I used this command:
```
/pickett_sphinx/teaching/EPP622_2024/test2/analysis/
```


To Create my directory 
```
mkdir smenezes
cd smenezes
```

To create a link to my directory
```
ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/test2/smenezes/
```

The first goal of this analysis is evaluate the quality control of the raw sequencing data, by trimming low-quality bases or adapter sequences from the reads. For this, were performed the following steps:

I create a subdirectory called 1_fastqc
```
mkdir 1_fastqc
```

Create a link to the 1_fastqc subdirectory
```
ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/test2/smenezes/1_fastqc
```
All the files were named with .fastqc