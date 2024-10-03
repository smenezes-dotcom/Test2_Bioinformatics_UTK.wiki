To navigate to the desired directory

´´´
cd /pickett_sphinx/teaching/EPP622_2024/analysis/smenezes/
´´´


To Create a new directory called test2

´´´mkdir test2
cd test2´´´

To create a link to the test2 directory

´´´ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/smenezes/test2´´´

Then, create a subdirectory called 1_fastqc

´´´mkdir 1_fastqc´´´

Create a symbolic link to the 1_fastqc subdirectory
´´´ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/smenezes/test2/1_fastqc´´´