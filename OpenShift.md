## Deployment

### Preperation

```bash
rhc app create binary --no-git
rhc configure-app –-no-auto-deploy -a binary
rhc configure-app --deployment-type binary -a binary
```

### .travis.yml

```yml
env:
  global:
    # $OPENSHIFT_LOGIN
    - secure: <secure>
    # $OPENSHIFT_PASSWORD
    - secure: <secure>

before_install:
  - openssl aes-256-cbc -K $encrypted_b48b31fc6699_key -iv $encrypted_b48b31fc6699_iv
    -in id_rsa.enc -out id_rsa -d
  - mv id_rsa ~/.ssh/id_rsa
  - chmod 600 ~/.ssh/id_rsa

install:
  - mvn clean install -Popenshift -B -V

after_success:
  - if [ "$TRAVIS_BRANCH" != "master" ]; then echo "No deployment because branch is not master."; exit 0; fi
  - cp webapps/ROOT.war binary/dependencies/jbossews/webapps/ROOT.war
  - cp -r .openshift/* binary/repo/.openshift
  - cd binary
  - tar -czvf ../webapps/binary.tar.gz ./
  - cd ..
  - gem install rhc
  - rhc deploy -a binary webapps/binary.tar.gz --no-force-clean-build -l $OPENSHIFT_LOGIN -p $OPENSHIFT_PASSWORD
```

## Auto-scaling
- [How to Host your Java EE Application with Auto-scaling](https://blog.openshift.com/how-to-host-your-java-ee-application-with-auto-scaling/)
- [How does scaling work in OpenShift?](https://help.openshift.com/hc/en-us/articles/202187174)
- [Customizing Autoscale Functionality in OpenShift](https://blog.openshift.com/customizing-autoscale-functionality-in-openshift/)
- [What are scaling threshold settings?](https://help.openshift.com/hc/en-us/articles/202535450)