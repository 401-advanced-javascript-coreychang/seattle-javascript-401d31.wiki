## Configuring GitHub and AWS Communication
1. While logged into GitHub, click your profile photo in the top right, then click Settings.
1. On the left, click Developer settings.
1. On the left, click Personal access tokens.
1. Click Generate new token and enter AWSCodePipeline for the name.
1. For permissions, select repo.
1. Click Generate token.
1. Copy the token somewhere so we can use it later.

Creating Our CodePipeline By Hand
1. Navigate to CodePipeline in the AWS Console.
1. Click Create Pipeline.
1. Enter a name for your Pipeline.
1. Select GitHub as the source provider.
1. Click Connect to GitHub. This will open a separate window where you sign into your GitHub account. Once signed in, you must grant repo access to AWS CodePipeline. This is the ## communication link between your GitHub repo and CodePipeline.
1. Select the repository you want to use in this Pipeline.
1. Enter master, or your default branch, in the Branch input.
1. Click Next.
1. For the Build provider we are going to choose AWS CodeBuild.
1. Select Create a new build project.
1. Enter a name for your Build project.
1. For the Environment image we will use an image provided by AWS CodeBuild.
1. Select Ubuntu as the operating system.
1. Select Node.js as the Runtime and nodejs:6.3.1 as the Version.
1. Leave Build specification as the buildspec.yml option.
1. In the CodeBuild service role section, we want to create a new service role.
1. Enter a name for the service role CodeBuild will use.
1. Leave the rest of the values at their default settings.
1. Click Save build project and then click Next.
1. For Deployment provider we want No deployment.
1. Click Next.