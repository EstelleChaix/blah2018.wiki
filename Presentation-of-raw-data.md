Raw data : 
* Manual annotation : From the annotation of the SeeDev task <https://sites.google.com/site/bionlpst2016/tasks/seedev>
* Automatic annotation : Provide with AlvisNLP
Raw data will be available on : <https://github.com/EstelleChaix/blah2018/tree/master/data_set>

Database as reference:
* Database: BioGRID : <https://downloads.thebiogrid.org/Download/BioGRID/Release-Archive/BIOGRID-3.4.156/BIOGRID-ORGANISM-3.4.156.tab2.zip>  -> File : BIOGRID-ORGANISM-Arabidopsis_thaliana_Columbia-3.4.156.tab2.txt 



|                     | Automatically | Manual       |  Database                                      |
|---------------------|---------------|--------------|------------------------------------------------|
| Raw data (relation) | 375           | 6851         | 39564                                          |
| Documents           | 56            | 21           | 1943                                           |
| Knowledge model     | 2 entities    | 16 entities  | 1 entities                                     |
|                     | 1 relation    | 21 relations | 2 kinds of interactions (genetic and physical) |

Merging of the different knowledge models : 
* 1 global genetic entity, normalized with the locus gene (ATXXXX)
* 5 kinds of relations : 
** bidirectional : “Interacts_With” and “Binds_To”
** unidirectional: “Regulates_Expression” “Regulates_Activity” and “Regulates_Accumulation” => will be merge in one kind of relation “Regulates”  
* Only binary (not n-ary events)
