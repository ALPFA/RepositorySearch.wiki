This wiki page explains the sequence in which the code has to be executed.

The first step in fetching java repositories is to get the list of projects that might be possible subjects for ALPFA algorithm to test. This step is done as below
# Fetch initial project list - using bat/sh files
1. Decide what type of projects you are looking for -> in our case we are interested in projects which might have testing, syntax errors,stand alone applications as key words and the primary language should be java.
2. Decide what projects you don't want to look -> in our case we don't want projects related to javascript, web-app development, android, ios apps etc.
3. Using github search API write a script that fetches the names of repositories that we are interested
4. The unix and windows version of the script can be found in [/resources](https://github.com/ALPFA/RepositorySearch/tree/master/ParseJSON/resources) directory
5. The Github API limits us to fetch only first 1000 results. Github support replied that can't provide a further increase in the rate limit for the Search API.
6. The further details of search API can be found [here](https://developer.github.com/v3/search/#about-the-search-api)
7. Please edit these script files to provide the directory location that is meaningful with your local machine. In my local machine these search results are placed in _/home/theja/ALPFA/SearchResults_ location

# Generate Project Metadata
The goal of this step is to collect project metadata. In the previous step we have the name of projects which are possible test subjects. Using those files we extract the following metadata

1. Get release details of projects which have more than 2 versions
2. Get IssueURLs of these projects and store them in an independent file

The above functionality is achieved by running GetProjectMetadata.java file from the src directory

Each project version details are stored on a separate directory named as project name as shown below:
![version details](https://github.com/ALPFA/RepositorySearch/blob/master/ParseJSON/images/versiondetails.png)