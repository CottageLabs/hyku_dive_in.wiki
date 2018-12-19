To get started with Hyku

 * [Clone the Hyku repository](https://github.com/samvera-labs/hyku)

 * Get Hyku running <br/>
    See https://github.com/samvera-labs/hyku#running-the-stack. You have a few ways of doing this
    1. Install all of the components and run Hyku without any additional packages - If you want to run Hyku natively in your computer, you would need to install all of the Hyrax prerequisites. See the [Hyrax getting started guide](https://github.com/samvera/hyrax#getting-started) for details, before running the individual components as stated in [Hyku running the stack](https://github.com/samvera-labs/hyku#for-development).
    2. Use [vagrant](https://github.com/samvera-labs/hyku#with-vagrant)
    3. Use [docker](https://github.com/samvera-labs/hyku#with-docker) - I use docker for my development and share my dev environment with docker. If you are not comfortable developing with docker, You could go half way and run rails alone interactively, but all of the other components using docker.
    4. Develop on [AWS](https://github.com/samvera-labs/hyku#on-aws)

 * Create a super admin user in Hyku <br/>
    https://github.com/samvera-labs/hyku/wiki/Create-super-admin-user <br/>
    Sign up a user in hyku <br/>
    ```
    bundle exec rake hyku:superadmin:grant[email_address_used_for_sign_up]
    ```

 * How to install solr so it's permanent (outside of solr_wrapper)
