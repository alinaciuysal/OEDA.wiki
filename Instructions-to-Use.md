## Step-by-step instructions to use OEDA

***
### Register & Login as a User
- In the landing page, register yourself as a user by providing a username & password. Using this information login to the system after registration. Make sure ElasticSearch is running on the provided host & port in `OEDA/Backend/oeda/databases/user_db_config.json`

### Create a Target System
- Navigate to `Target Systems` section and press `Create Target System` button
- You can customize your target system or select among available definitions from the pop-up. Make sure to fill-in the required fields.

### Create an Experiment
- Navigate to `Experiments` section and press `Create Experiment` button.
- Select a target system among available ones
- Provide a name for the experiment
- Select the data type to be considered
- Add at least one `Changeable Variable` to the experiment
- Provide parameters for `Changeable Variable(s)`
- Select and provide parameters for an `Execution Strategy`
- Press `Create Experiment` button on top-right
- Upon successful creation of experiment, you will be redirected to `Experiments` page

### Examine Experiment plots
- Navigate to `Experiments` section using the dashboard
- Press `Results` button to examine a newly-created experiment. Please wait for target system to be active and provide data. Plots will be updated in real-time.
- You can also see results of a successfully-completed experiment by pressing `Results` button in `Experiments` section.
- Different stages of experiment and different scales can be selected independently. Respective charts will be drawn upon these selections. 