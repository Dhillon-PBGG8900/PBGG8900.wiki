1. Downloads the files

```
https://drive.google.com/file/d/1hdKcsY2FPshxs19mMpvNB6BSuM-LtNco/view?usp=sharing

```
``` 
https://drive.google.com/file/d/1aABeXUPSyqpw91kQuxXIsaFwD0-n9eOe/view?usp=sharing
```
2. Transfer the file from computer to gacrc using this command

```
 scp C:/users/kd74605/Downloads/Fasta_1.txt.txt kd74605@txfer.gacrc.uga.edu:/scratch/kd74605/Exercise_1/

```
```
 scp C:/users/kd74605/Downloads/Fasta_2.txt.txt kd74605@txfer.gacrc.uga.edu:/scratch/kd74605/Exercise_1/
```
3. Create a nano script for counting fasta sequence
```
nano script.sh
```
```
grep -c ">" /scratch/kd74605/Exercise_1/Fasta_1.txt.txt
```

4. Run this command to get the result.
``` 
bash script.sh

```
5. Result-Output for 1st File is 11.
Using same command as above output for second file is 4.
