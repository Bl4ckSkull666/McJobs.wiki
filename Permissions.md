> mcjobs.jobs.all:
>   description: Allows the player to use all user jobs commands.
>   default: false
>   children:
>     mcjobs.jobs.join: true
>     mcjobs.jobs.leave: true
>     mcjobs.jobs.list: true
>     mcjobs.jobs.info: true

> mcjobs.admin:
>   description: Allows the use of the /jadm command.
>   default: op

> mcjobs.admin.leavedefault:
>   description: Allows a player to leave a default job.
>   default: op

mcjobs.admin.defaults:
  description: Allows the use of /jadm defaults to restore config.yml.
  default: op

mcjobs.jobs.join:
  description: Allows player to join jobs.
  default: false

mcjobs.jobs.leave:
  description: Allows player to leave a job. Should be used in conjunction with join.
  default: false

mcjobs.jobs.list:
  description: Allows the player to use /mcjobs list.
  default: false

mcjobs.jobs.info:
  description: Allows player to use /mcjobs job_name for info.
  default: false

mcjobs.jobsavail.all:
  description: Allows the player to join all jobs.
  default: false
  children:
    mcjobs.jobsavail.digger: true
    mcjobs.jobsavail.miner: true
    mcjobs.jobsavail.builder: true
    mcjobs.jobsavail.soldier: true
    mcjobs.jobsavail.woodsman: true
    mcjobs.jobsavail.tinkerer: true
    mcjobs.jobsavail.farmer: true
    mcjobs.jobsavail.toolmaker: true
    mcjobs.jobsavail.weaponsmith: true
    mcjobs.jobsavail.armorer: true
    mcjobs.jobsavail.fisherman: true
    mcjobs.jobsavail.baker: true
    mcjobs.jobsavail.alchemist: true
    mcjobs.jobsavail.enchanter: true
    mcjobs.jobsavail.brewer: true
    mcjobs.jobsavail.theurgist: true
    mcjobs.jobsavail.conjurer: true
    mcjobs.jobsavail.carpenter: true
    #if you use different job names, use the job name after mcjobs.jobsavail.[job name here]

mcjobs.world.all:
  description: Allows the player to earn money and xp in all worlds.
  default: false

mcjobs.paycreative:
  description: Pays a player even if they are in creative mode.
  default: false
