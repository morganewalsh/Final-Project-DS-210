Boston Crash Data Set Analysis
Goal: Identify Boston intersections with the most crash activity and visualize their frequency and severity patterns via histograms. 
Dataset: MassDOT Open Data Portal for Car Accidents. The range selected is the past 5 years, so 2021 to present. It has 22454 entries. Columns used include crash number, injuries, intersection, and coordinates.
Data Processing
Loaded with csv::Reader and deserialized into CrashRecord.
Transformed with .filter_map() into ProcessedCrashRecord:
Parsed date strings
Parsed time strings
Filtered rows missing coordinates
Modules
data_loader: Reads CSV and returns a vector of the processed data.
data_structures: Contains structs of CrashData and ProcessedCrashData and the  from_raw() constructor.
CrashRecord represents one row in crash_data.csv
ProcessedCrashData is cleaned and parse version of CrashRecord
ProcessedCrashRecord converts a raw crash record to a processed format


analysis:
group_by_intersections(): bins spatial data
build_crash_graph(): creates adjacency list
compute_degree_distribution(): maps node id to degree
top_n_high_degree_nodes(): identifies most connected intersections
is_severe(): filters fatal or injury crashes
visualization:
plot_degree_histogram(): renders a PNG bar chart
Main Workflow
Load and clean CSV data
Group crashes into clusters binned intersections
Create undirected graph based on proximity
Compute degree distribution
Plot histogram of node degrees
Print top 5 intersections by degree
 2–6 is repeated using only severe crashes rated by injuries 
TESTS

Test_struct_population: it checks to make sure ProcessedCrashRecord is using the function from_raw properly. It creates a sample crash record to check that strings are parsed correctly and coordinates are being preserved, which is the backbone of further analysis. 
Test_grouping: verifies that spatial clustering and graph building is working as expected. The two mock ProcessedCrashRecords should merge within their distance to each other so this makes sure clusters that should be added together are. Since there is only one graph node, that’s what it needs to check equality for in the graph. 


Findings: Few nodes had very high connectivity, which means that very few areas in Boston have high amounts of crashes or crashes that are severe. The top 5 intersections with high connectivity are likely busy or confusing intersections that become crash hot spots in the city. Top 5 crash severity clusters may have poor traffic planning or high speed limits compared with the rest of Boston. 
Usage Instructions 
This program takes data/crash_data.csv as input. If one wanted to use a different data set, it could be uploaded to the data file, and file_path in main should be changed to the csv title. Histograms output by this program are stored as pngs in histogram_output. 

Cargo run will return the generated histograms and a ranking of the 5 highest intersection clusters with crashes and then a second top 5 ranking of the clusters with the most severe crashes. 
Print statements used for debugging have been commented out but can be reinserted. Cargo test will run test modules for struct propagation and cluster logic. 

SOURCING:
I got help from chat gpt when debugging my histograms png as we hadn’t covered it in class. I read the git hub plotters documentation when first building my histogram generation function -> https://plotters-rs.github.io/book/basic/basic_data_plotting.html 

When making my clusters, I had lightly researched other forms of analyzing crash data and found this paper talking about using euclidean distance to measure the distance between the clusters and I found it works well (I think at least) in my function. Link: https://www.nature.com/articles/s41598-024-81121-7 
