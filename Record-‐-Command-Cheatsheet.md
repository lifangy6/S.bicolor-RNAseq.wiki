# 1. Markdown

* Superscript
```
<sup></sup>
```

* Subscript
```
<sub></sub>
```

* [Table Generator](https://www.tablesgenerator.com/markdown_tables)


# 2. SciNet Niagara

## 2.1 Log in

```
ssh USERNAME@niagara.scinet.utoronto.ca
```

## 2.2 Slurm Job

Use `sbatch` to submit a job:
```
sbatch job_script.sh
```

## 2.3 Scratch Disk Purging

Check the change time:
```
ls -lu 
```

Recursively `touch` files (update ctime):
```
find /path/to/directory -type f -exec touch -a {} +
```

## 2.4 Moving Data
First, `cd` to the desired folder under system command:
```
cd Sbicolor_transfer
```

Use `scp` to copy the data from niagara to local:
```
scp -r USERNAME@niagara.scinet.utoronto.ca:/scratch/n/nprovart/USERNAME/path-to-files .
```