## Practice session simulation

You can run simulation of a practice session by `simulate_practice` management command:

`./manage.py simulate_practice --behavior=genius --max-instances=10`

It will output the simulation to the standard output (in human readable format) and store it in CSV for later processing in `practice/simulated-data/practice-simulation-{timestamp}.csv`.

**Arguments:**
* `behavior` - One of {interactive,genius,stupid}. You can add another behaviors in `practice/services/simulated_students.py`.
* `max-instances` - Limit on maximum number of task instances of the simulated session.
* `max-time` - Limit on maximum solving time of the simulated session.