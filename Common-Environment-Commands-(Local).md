# Starting Environment
This assumes you have set up the environment and RubyMine using the relevant document.

1. Start background services (Solr, CloudCrowd): `sh start_services.sh`
2. Launch debug server from RubyMine (bug icon, make sure 'Development:documentcloud' is selected)
3. Send browser to http://localhost:1234

# Rebuild Translations
`bundle exec rake translations:compile`
