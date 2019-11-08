Okay let us start.

First look what you need, when you will be create a message for regions that comes in chat on player enter the defined region, then we use rmsg. Will you set a message for a clickable NPC, then use emsg as first parameter in the command.

Our example message will be display on end:
> Hey (playername),
> you style look like a Miner.
> Come and join the Miner Company now.
> [Join the Miner Company] ( on click "/jobs join miner" / the hover will display "go down in the mine everyday blackman"

Ok now we will open a builder for job miner and langauge german and using region message. ( if you wish to create a message for your default language, don't add a langauge to command. )
Type:
`/jadm rmsg begin miner german`

Next we will add the first line:
`/jadm rmsg add Hey %p,`

Now let us tell the builder that we will write in the next line again.
`/jadm rmsg break`

The second message will be add now:
`/jadm rmsg add your style look like a great %j`

Next line again please:
`/jadm rmsg break`

Add third line:
`/jadm add Come and join the Miner Company now.`

Okay last break now:
`/jadm rmsg break`

Oh yeah now comes the button, first the button optic:
`/jadm rmsg add &f[&aJoin the &e%j &aCompany&f]`

Now let us add extra text on mouse over the button:
`/jadm rmsg hover go down in the mine everyday blackman.`

As highlight , let us make it to a real button:
`/jadm rmsg click run_command /jobs join %j`

But wait, a Info button in the same line will be cool.
`/jadm rmsg add [space][space][space][space][space][space][space][space][space][space]`
This add us 10 spaces after the join button.

Now the info button please:
`/jadm rmsg add &f[&aInfos about &e%j &f]`

Real button needs a mouse over too
`/jadm rmsg hover Display all Information about the %j.`

Wizard us a button:
`/jadm rmsg click run_command /jobs info %j`

Last but not least we save it:
`/jadm rmsg save`

Before we begin a new build, let us do fast clear the buiilder:
`/jadm rmsg clear`


Now you can enter the zone and the message comes in chat. ( Don't forget to set the region with help of WorldEdit and /jadm region set jobname )

