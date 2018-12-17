## Hyku code base
https://github.com/samvera-labs/hyku/tree/b80279215a0349e4d1a58d20cf4d7319c3def0d2

Hyku uses the following gems
  * Blacklight <br/>
    for UI search and display <br/>
    https://github.com/projectblacklight/blacklight <br/>
  * QA <br/>
    Used for controlled vocabularies <br/>
    https://github.com/samvera/questioning_authority <br/>
 * Browse everything  <br/>
    Allows users to upload files from their cloud storage <br/>
    https://github.com/samvera/browse-everything <br/>
    To support this you need to create developer accounts with each of the cloud service providers. See https://github.com/samvera/browse-everything/wiki/Configuring-browse-everything

## Quick introduction to SOLR

See http://www.solrtutorial.com/solr-in-5-minutes.html

## Quick intro to RDF
see http://www.linkeddatatools.com/introducing-rdf

## Sidekiq, redis, and active job
All of the backround jobs are written as rails active jobs run using siedkiq and redis.

In Hyku active jobs is extended so it understands tenants (activeJob)

Sidekiq config file in Hyku
 * This is available in config/initializers/sidekiq.rb
 * This uses redis to run the background jobs

Sidekiq is used for the following
 * File charecterization - using fits
 * Derivatives - libre office
 * Fixity checks
 * Virus checking

To run sidekiq
```
bundle exec sidekiq
```
## Steps to install fits (On Ubuntu)
  * Install Java if not already installed
  * Download Fits
    ```
    cd /home/appuser 
    wget http://projects.iq.harvard.edu/files/fits/files/fits-1.0.5.zip 
    sudo apt-get install unzip
    unzip fits-1.0.5.zip
    ```
  * Make fits.sh an executable 
    ```
    cd fits-1.0.5/
    chmod a+x fits.sh
    ```
  * Test fits.sh -h return a value 
    ```
    ./fits.sh -h
    ```
  * Modify config/initializers/hyrax.rb and set the full path for fits in it
    ```
    config.fits_path = "/home/appuser/fits-1.0.5/fits.sh"
    ```


## Next steps

1. Demo the following
   * Hyku with multi tenant enabled
      * Create a super admin user
   * generate a new work type (generate Dataset interactively)
      * Add 2 fields to the work (one nested field may be)
      * Index the fields
      * Add a view

2. How is memcache used in Hyku?

3. [Add a new workflow in Hyku](https://github.com/CottageLabs/hyku_dive_in/wiki/Creating-a-new-workflow-in-Hyku)