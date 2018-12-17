# Steps to create a two-step mediated workflow

1. Define the workflow on a white board or paper <br/>
    Extending from the [One-step mediated deposit workflow](https://github.com/samvera-labs/hyku/blob/b80279215a0349e4d1a58d20cf4d7319c3def0d2/config/workflows/mediated_deposit_workflow.json), a two-step mediated workflow will need 
    * a new state 
    * A user role who can access records in that state and how the permissions change for the other users
    * The states from which you can enter this new state
    * The states you can transition to from this states
    * If any notifications need to be sent

2. Write out the workflow in JSON and add it to [config/workflows](https://github.com/samvera-labs/hyku/blob/b80279215a0349e4d1a58d20cf4d7319c3def0d2/config/workflows/)

3. Create role and assign  users to the new role in Hyku

4. Load the workflow

5. Restart Hyku, create a new work and test the workflow

## Hyrax guide on workflows
 * [Defining a workflow](https://github.com/samvera/hyrax/wiki/Defining-a-Workflow)
 * [Explaining the one step mediated deposit workflow](https://github.com/samvera/hyrax/wiki/Mediated-Deposit-Workflow)

