Luukkaisen ohjeet: https://github.com/HY-TKTL/TKT20007-Ohjelmistotuotantoprojekti/tree/master/openshift  
Login-komento testiklusterille: https://console-openshift-console.apps.ocp-test-0.k8s.it.helsinki.fi/  
Login-komento tuotantoklusterille: https://console-openshift-console.apps.ocp-prod-0.k8s.it.helsinki.fi/  
Käynnistä uudelleen: oc rollout restart deployment finlex-lukija-dep  
Pakota imagen päivitys: oc import-image finlex-lukija:[staging jos testiympäristö, production jos tuotanto]  
Tuotanto-ympäristö: https://finlex-lukija-ohtuprojekti-staging.ext.ocp-prod-0.k8s.it.helsinki.fi  
Testi-ympäristö: https://finlex-lukija-ohtuprojekti-staging.ext.ocp-test-0.k8s.it.helsinki.fi  