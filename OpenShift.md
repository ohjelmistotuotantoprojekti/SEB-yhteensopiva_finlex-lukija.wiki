Luukkaisen ohjeet: https://github.com/HY-TKTL/TKT20007-Ohjelmistotuotantoprojekti/tree/master/openshift  
Login-komento: https://console-openshift-console.apps.ocp-test-0.k8s.it.helsinki.fi/topology/all-namespaces?view=list  
Käynnistä uudelleen: oc rollout restart deployment finlex-lukija-dep  
Pakota imagen päivitys: oc import-image finlex-lukija:staging