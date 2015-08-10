  347  rhc app create solr jbossews-2.0 -s -g large --region aws-us-east-1
  348  ls
  349  cd solr/
  350  ls
  351  git rm -rf src/ pom.xml
  352  git commit -a -m "Removing default files"
  353  git remote add upstream -m master https://github.com/lcheng61/openshift-solr-quickstart
  354  git pull -s recursive -X theirs upstream master
  355  git commit -am "Added Solr Quickstart"
  356  git push
  357  ls
  358  cd ..
  359  ls
  360  cd -
  361  ls
  362  emacs .openshift/config/tomcat-users.xml 
  363  vi .openshift/config/tomcat-users.xml 
  364  vi .openshift/config/web.xml 
  365  git commit -a -m "tomcat security; optional solr security"
  366  ls
  367  find ./ -type d -name "core" -print
  368  cd webapps/
  369  ls
  370  cd ..
  371  find ./ -type f -name "schema.xml" -print
  372  cd solr.home/collection1/conf/
  373  mv schema.xml schema.xml_bk
  374  emacs schema.xml
  375  :q
  376  vi schema.xml
  377  git commit -a -m "update schema.xml with the one elgg_solr provided"
  378  git push origin master:master
