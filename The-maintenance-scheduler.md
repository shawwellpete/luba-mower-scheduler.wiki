<html>
<head>

</head>
<body>

<p class="p1">Of course!</p>
<p class="p1">Here’s a simple, clean <span class="s1"><b>Wiki page</b></span> you can <span class="s1"><b>copy and paste</b></span> into your GitHub Wiki or even use as a <span class="s2">README.md</span> if you prefer.</p>
<p class="p2"><span class="s3"><hr></span></p>
<p class="p2"><span class="s3"><h1><b>🛠️ Blade Maintenance System for Luba Mower (Home Assistant)</b></h1></span></p>
<p class="p3"><br></p>
<p class="p2"><span class="s3"><h2><b>Overview</b></h2></span></p>
<p class="p3"><br></p>
<p class="p1">This project tracks blade wear on a Mammotion Luba mower and intelligently manages blade maintenance in <span class="s1"><b>Home Assistant</b></span>.</p>
<p class="p3"><br></p>
<p class="p1">You get:</p>
<p class="p2"><span class="s3"><ul><li>
<p class="p1">Accurate tracking of <span class="s1"><b>mowing hours</b></span> since the last maintenance.</p>
</li><li>
<p class="p1">A <span class="s1"><b>4-step maintenance process</b></span> (swap discs, rotate blades, swap discs again, replace blades).</p>
</li><li>
<p class="p1">A <span class="s1"><b>Mushroom card UI</b></span> to track progress and visually highlight the current step.</p>
</li><li>
<p class="p1">A <span class="s1"><b>confirmation popup</b></span> before each action.</p>
</li><li>
<p class="p1">Full integration with your Home Assistant Dashboard.</p>
</li></ul></span></p>
<p class="p2"><span class="s3"><hr></span></p>
<p class="p2"><span class="s3"><h2><b>How It Works</b></h2></span></p>
<p class="p3"><br></p>
<p class="p1">The system tracks <span class="s1"><b>task duration</b></span> (actual mowing seconds) using <span class="s2">sensor.labby_task_duration</span>.</p>
<p class="p1">When you complete a maintenance step (via a tap on the dashboard button), the following happens:</p>
<p class="p2"><span class="s3"><ul><li>
<p class="p1">Home Assistant stores the total mowing seconds so far into <span class="s1">input_number.blade_maintenance_tasktime_saved</span>.</p>
</li><li>
<p class="p1">A template sensor (<span class="s1">sensor.hours_since_last_blade_maintenance</span>) continuously calculates mowing hours since the last reset.</p>
</li><li>
<p class="p1">You always know <span class="s1"><b>how long</b></span> your blades have been working since the last maintenance action.</p>
</li></ul></span></p>
<p class="p2"><span class="s3"><hr></span></p>
<p class="p2"><span class="s3"><h2><b>Key Entities</b></h2></span></p>



Entity | Purpose
-- | --
sensor.labby_task_duration | Running total of mowing seconds.
input_number.blade_maintenance_tasktime_saved | Saved mowing time at last maintenance step.
sensor.hours_since_last_blade_maintenance | Hours since last blade maintenance (live calculation).
input_select.blade_maintenance_stage | Tracks maintenance stage (swap discs, rotate blades, etc.).




<p class="p1"><br></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>Maintenance Stages</b></h2></span></p>
<p class="p1"><br></p>
<p class="p3">The blade maintenance rotates through these stages automatically:</p>
<p class="p2"><span class="s1"><ol start="1"><li>
<p class="p1"><span class="s1"><b>Swap discs</b></span> (move each disc to the opposite side).</p>
</li><li>
<p class="p1"><span class="s1"><b>Rotate blades</b></span> (rotate blades to use the unused cutting edges).</p>
</li><li>
<p class="p1"><span class="s1"><b>Swap discs again</b></span> (return to original side but reversed).</p>
</li><li>
<p class="p1"><span class="s1"><b>New blades</b></span> (install brand new blades).</p>
</li></ol></span></p>
<p class="p1"><br></p>
<p class="p3">After completing all 4 steps, the cycle starts again.</p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>Example Dashboard Features</b></h2></span></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">The button shows <span class="s1"><b>“Maintenance”</b></span> at all times.</p>
</li><li>
<p class="p1">Popup shows <span class="s1"><b>4 maintenance stages</b></span> with color highlights:</p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1"><span class="s1"><b>Orange</b></span> = current stage.</p>
</li><li>
<p class="p1"><span class="s1"><b>Grey</b></span> = other stages.</p>
</li></ul></span></p>
</li><li>
<p class="p1"><span class="s1">Secondary info shows </span><b>hours since last maintenance</b><span class="s1">.</span></p>
</li><li>
<p class="p1">Clicking a stage triggers:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1"><b>Security confirmation</b><span class="s1"> prompt.</span></p>
</li><li>
<p class="p1">Then updates the maintenance stage and resets the baseline time.</p>
</li></ul></span></p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>Script Details</b></h2></span></p>
<p class="p1"><br></p>
<p class="p4"><span class="s2"><b>Script:</b></span><span class="s3"> </span>script.blade_maintenance_done</p>
<p class="p1"><br></p>
<p class="p5"><b>What it does:</b><b></b></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Advances the maintenance stage to the next step.</p>
</li><li>
<p class="p1"><span class="s1">Saves the current </span>sensor.labby_task_duration<span class="s1"> value to </span>input_number.blade_maintenance_tasktime_saved<span class="s1">.</span></p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>Important Notes</b></h2></span></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1"><span class="s1">If Home Assistant is restarted, the </span>sensor.hours_since_last_blade_maintenance<span class="s1"> may show as </span>unknown<span class="s1"> until </span>sensor.labby_task_duration<span class="s1"> updates again.</span></p>
</li><li>
<p class="p1">No manual resets required — the system runs fully automatically based on mower operation.</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>Related Projects</b></h2></span></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1"><a href="https://github.com/mikey0000/Mammotion-HA">Mammotion Home Assistant Integration</a></p>
</li><li>
<p class="p1"><a href="https://github.com/piitaya/lovelace-mushroom">Mushroom Cards</a></p>
</li><li>
<p class="p1"><a href="https://github.com/thomasloven/hass-browser_mod">Browser Mod</a></p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h1><b>📸 Screenshots (optional)</b></h1></span></p>
<p class="p1"><br></p>
<blockquote style="margin: 0.0px 0.0px 0.0px 15.0px; font: 21.0px '.AppleSystemUIFont'; color: #0e0e0e">You can add screenshots of your dashboard showing the Maintenance button and popup here.</blockquote>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p3">Would you also like me to format it a second way if you want to post it into GitHub’s <i>Wiki section</i> separately? 🚀</p>
<p class="p3">(If yes, I’ll prepare a second version that’s even more “Wiki style”!)</p>

</body>
</html>Of course!
Here’s a simple, clean Wiki page you can copy and paste into your GitHub Wiki or even use as a README.md if you prefer.

⸻

🛠️ Blade Maintenance System for Luba Mower (Home Assistant)

Overview

This project tracks blade wear on a Mammotion Luba mower and intelligently manages blade maintenance in Home Assistant.

You get:
	•	Accurate tracking of mowing hours since the last maintenance.
	•	A 4-step maintenance process (swap discs, rotate blades, swap discs again, replace blades).
	•	A Mushroom card UI to track progress and visually highlight the current step.
	•	A confirmation popup before each action.
	•	Full integration with your Home Assistant Dashboard.

⸻

How It Works

The system tracks task duration (actual mowing seconds) using sensor.labby_task_duration.
When you complete a maintenance step (via a tap on the dashboard button), the following happens:
	•	Home Assistant stores the total mowing seconds so far into input_number.blade_maintenance_tasktime_saved.
	•	A template sensor (sensor.hours_since_last_blade_maintenance) continuously calculates mowing hours since the last reset.
	•	You always know how long your blades have been working since the last maintenance action.

⸻

Key Entities

Entity	Purpose
sensor.labby_task_duration	Running total of mowing seconds.
input_number.blade_maintenance_tasktime_saved	Saved mowing time at last maintenance step.
sensor.hours_since_last_blade_maintenance	Hours since last blade maintenance (live calculation).
input_select.blade_maintenance_stage	Tracks maintenance stage (swap discs, rotate blades, etc.).



⸻

Maintenance Stages

The blade maintenance rotates through these stages automatically:
	1.	Swap discs (move each disc to the opposite side).
	2.	Rotate blades (rotate blades to use the unused cutting edges).
	3.	Swap discs again (return to original side but reversed).
	4.	New blades (install brand new blades).

After completing all 4 steps, the cycle starts again.

⸻

Example Dashboard Features
	•	The button shows “Maintenance” at all times.
	•	Popup shows 4 maintenance stages with color highlights:
	•	Orange = current stage.
	•	Grey = other stages.
	•	Secondary info shows hours since last maintenance.
	•	Clicking a stage triggers:
	•	Security confirmation prompt.
	•	Then updates the maintenance stage and resets the baseline time.

⸻

Script Details

Script: script.blade_maintenance_done

What it does:
	•	Advances the maintenance stage to the next step.
	•	Saves the current sensor.labby_task_duration value to input_number.blade_maintenance_tasktime_saved.

⸻

Important Notes
	•	If Home Assistant is restarted, the sensor.hours_since_last_blade_maintenance may show as unknown until sensor.labby_task_duration updates again.
	•	No manual resets required — the system runs fully automatically based on mower operation.

⸻

Related Projects
	•	[Mammotion Home Assistant Integration](https://github.com/mikey0000/Mammotion-HA)
	•	[Mushroom Cards](https://github.com/piitaya/lovelace-mushroom)
	•	[Browser Mod](https://github.com/thomasloven/hass-browser_mod)

