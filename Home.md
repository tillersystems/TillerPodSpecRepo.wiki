# Welcome to the TillerPodSpecRepo wiki!

## Step to create a POD: 

pod lib create RepoName

Edit .podspec (summary / definition / dependency)

Push repo on github

Create and Push Tags


## Run: 

pod repo add RepoName SpecRepoURL

pod repo push RepoName RepoName.podspec



## In project podfile: 

source 'SpecRepoURL'

pod 'RepoName', :git => 'gitRepoUrl'