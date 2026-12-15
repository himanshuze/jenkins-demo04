pipeline {
          agent any
          stages {
          stage(&#39;Build&#39;) {
          steps {
          sh &#39;echo &quot;Building application&quot;&#39;
          sh &#39;mkdir -p dist&#39;
          sh &#39;git rev-parse --short HEAD &gt; dist/version.txt&#39;
}
}
stage(&#39;Test&#39;) {
                       steps {
                       sh &#39;test -s dist/version.txt&#39;
                       sh &#39;cat dist/version.txt&#39;
}
}
stage(&#39;Release&#39;) {
                          steps {
                          archiveArtifacts artifacts: &#39;dist/version.txt&#39;
}
}
}
post {
                         success {
                         echo &#39;Pipeline completed successfully&#39;
}
  failure {
echo &#39;Pipeline failed; inspect console output&#39;
}
}
}
