# Two cases from practice

Two problems from my own server and code. Both looked like something else at first. In both I measured before I changed anything.

## Case 1 — The sensor that never appeared

### Symptom

Home Assistant ran in a virtual machine on my home server. A REST sensor was supposed to pull rainfall data for the next two hours from a small local service every five minutes. After a restart the sensor never appeared. The configuration was valid and the configuration check passed.

### What I measured

The Home Assistant log showed `Timeout while fetching data` with the service address in the message. I opened that address from the host: the service answered HTTP 200 and returned fresh data. The same request from the virtual machine ended in a timeout. Two places in one network gave opposite answers.

So I stopped guessing and walked the path layer by layer. I checked that the service was running and answering, that the address was the same, and that the only difference was where I asked from. "The sensor does not work" became "the connection from the virtual machine to one port does not work".

### Cause

The host firewall was set to default deny. From the internal VM network it allowed only a few chosen ports. The service port was not among them. That is why the connection worked from the host and not from the virtual machine. The sensor never received data, so it was never created. The error message talked about data, the cause was in the network.

### Fix

I added one rule: allow that port from the address range of the internal VM network. I changed nothing else. No turning the firewall off, no temporary allow-all.

### Verification

After a restart the sensor appeared. It carried 13 steps at ten-minute intervals, and the `last_updated` time moved by exactly five minutes, from 06:22:36 to 06:27:36. The `generated_at` time at the source was fresh. That verified three things at once: the connection passed, the refresh runs at the right interval, and the data is not from a cache.

### Lesson

"It works on the host" is not the same as "it works from the virtual machine"; I read the log as a hypothesis and test it by measuring from both sides.

## Case 2 — The chart that never drew

### Symptom

A weather card was supposed to draw a bar chart of rainfall for the next two hours. The data arrived, the row with values existed, but instead of a chart there was only the sentence "nothing in the next 2 h".

### What I measured

First I checked the input: the data in the entity was there, current and in the right shape. Then I looked at the output a person sees, and it was missing. I opened the card code and looked for the place where it decides between a chart and a text. I found a condition that returned text instead of SVG when the sum was zero.

Then I checked how often the sum is zero. The rainfall steps are almost always zero, so the condition was true almost always. The chart was therefore never drawn, not occasionally missed.

### Cause

There was a shortcut in the code. Whoever wrote it wanted to save space for the dry state, but decided by the sum of values instead of by whether drawing makes sense. A zero sum is not an exception, it is the normal state. The shortcut therefore took the common case too.

### Fix

I removed the shortcut. The dry state now means a flat zero line in the chart plus a short sentence in the header. The SVG is always drawn, just with different data.

### Verification

I rendered the card in a headless browser against live data. In the dry state it drew one bar with an axis of 07:40 / 08:40 / 09:40. A second run with rainfall confirmed the bars changed with the data. I verified the output, not the input.

### Lesson

Testing the data is not enough; you have to test the output a person actually sees.
