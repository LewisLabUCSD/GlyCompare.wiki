Welcome to the GlyCompare wiki!
# What is GlyCompare?
GlyCompare is a novel method wherein glycans from glycomic data are decomposed to a minimal set of intermediate substructures, thus incorporating shared intermediate glycan substructures into all comparisons of glycans.

# Run GlyCompare on Website

https://glycompare.herokuapp.com

If you run into RAM exceed problems, please contact us. We can run it for you on our lab server. 

## Input Files

In the "Update your own dataset" page, the sections with "*" are required inputs. Please rigorously follow the naming instructions of your input files in the following sections. 

### Mandatory Inputs

#### 1. Dataset Name

- This is the name of your project. If your dataset is published, usually name it as \<last name of the first author\>_\<year published\> (i.e. Sibille_2016). 

#### 2. Abundance Table

- This is a CSV file named as \<Dataset Name\>_abundance_table.csv, where \<Dataset Name\> is exactly the one you filled in the Dataset Name section. 
- The row entries are samples. The columns are glycans. The table is expected to contain column names as glycan names and row names as sample names. 
[[https://github.com/LewisLabUCSD/GlyCompare/blob/dev/wiki_pictures/example_abundance_table.png]]

#### 3. Variable Annotation

- This is a CSV file named as \<Dataset Name\>_variable_annotation.csv, where \<Dataset Name\> is exactly the one you filled in the Dataset Name section. 
- The annotation file should have a column called "Name" that contains glycan names. Dependent on whether your dataset is compositional or structural, the other required column is either "Glycan Structure" for structural data or "Composition" for compositional data. 
<br><br>
- Structure dataset variable annotation example: \
[[https://github.com/LewisLabUCSD/GlyCompare/blob/dev/wiki_pictures/example_var_annot_structure.png]]
<br><br>
- Compositional dataset variable annotation example: \
[[https://github.com/LewisLabUCSD/GlyCompare/blob/dev/wiki_pictures/example_var_annot_composition.png]]

## Input Parameters



# Install GlyCompare
