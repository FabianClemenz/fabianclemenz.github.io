+++
title = "Designing a 3D Print by Talking to Blender"
authors = ["Fabian Clemenz"]
description = "Connecting Claude Code to Blender through MCP and designing a hood for my doorbell camera. What worked, what came out mirrored, and what you should know about security"
tags = ["3D Printing", "MCP", "Claude Code", "Python"]
images = ["images/posts/blender-hood-v1-v2.png"]
categories = ["Maker", "Programming"]
slug = "blender-mcp-3d-printing"
date = 2026-11-28T17:45:00+01:00
draft = false
+++
#### *or: My left is not your left*

On cold mornings, the camera of our doorbell sees nothing but fog. The lens is covered in dew, and it can simply be wiped off. What's missing is a small roof. I own a 3D printer, but I'm not somebody who quickly models a part in Blender.

So I tried something else: I connected Claude Code to Blender and described what I needed. About 20 minutes later, I had a model I could work with. Here is how it went, including the part where everything was the wrong way round.

## The setup

The Model Context Protocol (MCP) lets an AI client use tools, in this case a running Blender. There are two parts:

```text
Claude Code  <->  MCP server  <->  Blender add-on
```

I use the [official MCP server](https://www.blender.org/lab/mcp-server/) from Blender Lab.

**In Blender:** add the extension repository `https://lab.blender.org/` in the preferences, install the MCP add-on and enable it. It listens on `localhost:9876`.

**For Claude Code:** clone the server and register it for your project folder:

```bash
git clone https://projects.blender.org/lab/blender_mcp.git
claude mcp add blender -- uv run --directory "$(pwd)/blender_mcp/mcp" blender-mcp
```

Then restart Claude Code and check the connection with `/mcp`. Blender has to be running.

### A trap: two projects, one name

There is also a popular community project called `blender-mcp`. It has its own add-on, uses the same port, and its command has the same name. But the two don't speak the same protocol.

We had the official add-on in Blender and the community server on the other side. The result wasn't an error message, just a timeout: the server asked its question and never got an answer. If your connection hangs, first check whether both parts come from the same project.

## Describing instead of modelling

My first description was "rain protection for the doorbell". The most useful thing Claude did was ask a question: is the fog on the outside of the lens or on the inside?

On the outside. That changed the whole design. Dew forms because the lens radiates its heat towards the cold night sky and gets colder than the air around it. Astronomers know the problem and put a dew shield on their telescopes. So I didn't need protection from rain, but a roof that blocks the view of the sky. It has to be deeper, with side walls that reach further forward.

The rest came from the conversation as well:

* The doorbell sits on a corner wedge, so the roof has to follow its angle.
* I didn't want to drill new holes. A thin plate goes between the wall and the wedge and uses the existing screws.
* The bottom stays open, because that's where the screw for changing the battery is.

## A script instead of a model

Claude didn't click a model together. It wrote a Python script that builds it, with all dimensions at the top:

```python
P = dict(
    # Doorbell (Ring spec: 128 x 62 x 28 mm, H x W x D)
    db_h=128.0,
    db_w=62.0,
    # Wall screw holes in the wedge, (x, z) relative to wedge centre
    holes=[(0.0, 45.0), (0.0, -45.0)],  # ASSUMPTION
    # Hood
    wall=2.5,  # roof / cheek thickness
    plate_t=3.0,  # back plate thickness
    overhang=25.0,  # roof projection beyond doorbell front face
    roof_tilt=5.0,  # deg, roof slopes down away from wall
)
```

As a developer, this is what convinced me. The model is code. I can read it, put it into git and change a number instead of moving vertices around. If the roof turns out to be too short, I change `overhang` and run it again.

Also note the word `ASSUMPTION`. We could find the size of the doorbell, but not the exact dimensions of the wedge. Even the angle is 15° or 20°, depending on which page of the manufacturer you read. Every guessed value is marked, so I know what I have to measure before printing.

## Claude can look at its work

Through MCP, Claude can not only run code in Blender, but also take screenshots and check the mesh. That makes a loop possible: build, check, correct.

The first version had six broken edges where two surfaces were lying exactly on top of each other. For a 3D printer that's a problem, because it needs a closed volume. Claude noticed it, let the parts overlap a little, closed one last gap, and checked again. I only read along.

## And then it was mirrored

The first draft looked great. It was also wrong.

![Left: the mirrored first version. Right: the corrected version](/images/posts/blender-hood-v1-v2.png)

I had said that the camera looks to the left. In the model, it looked to the right. The reason: in the coordinate system of the script, the X axis pointed to the *viewer's left* when you stand in front of the door. The model was consistent, the checks were green, and the screenshot looked plausible. Only somebody who knows the real door could see the mistake.

The corrected version from above, with the wall at the top. The grey part is the wedge, the darker one the doorbell:

![Top view: back plate, wedge, doorbell and the roof above them](/images/posts/blender-hood-top.png)

The script now explains in a comment whose left is meant. Claude also deleted the mirrored file, so that nobody prints it by accident.

## Security: this runs code on your machine

The MCP server can execute any Python code inside Blender, and Blender's Python can do whatever your user account can do: read files, delete files, open network connections. There is a protection against some typical mistakes, but the developers call it a "weak sandbox" in the source code and add that it "isn't really a sandbox".

So:

* **Keep it local.** The add-on listens on `localhost`. Leave it that way and never make this port reachable from outside. There is no login in front of it.
* **Stop the add-on** when you don't need it.
* **Register it for one folder only**, as shown above, not for all your projects.
* **Read the code** before you approve it.
* **Save your file first**, especially when you're working on something you care about.

## Is it finished?

No. The hood hasn't been printed yet. First I have to measure the wedge, because the positions of the screw holes are still guessed. After that, I'll print only a thin test plate to check the holes, before I spend hours on the complete part. And whether the roof really keeps the dew away, only a cold morning can tell.

## Conclusion

For functional parts like this, describing works surprisingly well. The geometry was the easy part for Claude. What it couldn't know was my front door.

My tips:

1. Describe the **problem**, not the solution. "The lens gets foggy" led to a better design than "I need a rain cover".
2. Ask for a **parametric script**, not just a model.
3. Let every guessed dimension be **marked**.
4. Say whose **left and right** you mean.
5. Compare the result with the real thing before you print it. A clean mesh can still be the wrong part.
