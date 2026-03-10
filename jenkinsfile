pipeline{
agent any
stages{
stage('checkout'){
step{
echo 'checking out repo'
git 'https://github.com/michealnadar68-droid/helloworld/new/main
}
}
stage('Publish'){
step{
publishHTML([
allowmissing:true,
alwaysLinktoLastBuild:false,
KeepAll:false,
reportDir:'.',
reportFiles:'Index.html
reportName:'My HTML PIPE PAGE'
])
}
}
}
}
