# Conception du simulateur Timber WALL-E

## Diagramme de déploiement

## Sécurité 

Il est important de sécuriser les communications entre l'API Robiot et le simulateur. Pour cela, l'utilisation de certificat sur les serveurs Tomcat permet d'assurer :
- confidentialité
  - chiffrage des communication
- intégrité
  - assurance de non corruption des données
  - assurance de provenance des communications

Nous visons la mise en place du TLS 1.3 ( https://www.ssi.gouv.fr/guide/recommandations-de-securite-relatives-a-tls/ )

[Guide de configuration](https://riptutorial.com/fr/tomcat/example/21050/configuration-ssl---tls)

Il est aussi important de bien configurer le serveur Tomcat de l'application

https://blog.marcfredericgomez.fr/pci-dss-guide-de-durcissement-apache/