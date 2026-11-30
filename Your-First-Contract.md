# Your First Contract

In this tutorial you'll build **Mun Flag Run**: land on the Mun, plant a flag, and come home. It's offered once the player has orbited the Mun, pays a bonus for the flag, and sends a congratulations message at the end.

Along the way you'll use the core skills for every contract: settings, requirements, a chain of objectives, per-objective rewards, an action, validation and export. It takes about 15 minutes.

> If you haven't opened the editor yet, read [Getting Started](Getting-Started) first.

**What we're building:**

```
[Start] ── Contract Settings (docked)
   │
   ▼
[Landed Vessel: Mun] ──▶ [Plant Flag: Mun] ──▶ [Return Home] ──▶ [Message Inbox]
                              └─ Objective Options (docked): +15,000 funds

(not connected)  [Requires: Body Milestone: Orbit, Mun]
```

![The finished Mun Flag Run contract on the canvas, laid out as in the diagram above.](images/tutorial-finished-graph.png)

---

## Step 1: Create and name the contract

1. Main menu → **Contract Builder** → create a new contract.
2. Click the **title field** at the top and type `Mun Flag Run`.

The canvas already has a **Start** node with **Contract Settings** docked to it.

## Step 2: Fill in Contract Settings

Click the **Contract Settings** node. In the settings pane on the right, set:

| Field | Value | Why |
|---|---|---|
| Description | `The Mun is right there. Land on it, plant a flag, and bring everyone home.` | The main text in Mission Control |
| Reward: funds | `60000` | Paid on completion |
| Reward: science | `15` | |
| Reward: reputation | `10` | |
| Advance funds (on accept) | `10000` | Paid up front |
| Penalty: reputation | `10` | Lost if the contract fails |
| Prestige | `Significant` | Mission Control's star rating |
| Target body | `Mun` | Scales rewards and groups the contract with other Mun contracts |

Leave the rest at their defaults: not repeatable, can be declined and cancelled, no deadline.

![The Contract Settings pane filled in as in the table above.](images/tutorial-contract-settings.png)

**Tip:** leave *Synopsis* and *Completion message* empty and the export writes sensible ones for you.

## Step 3: Add a requirement

We only want this offered once the player has been to Mun orbit.

1. From the **Contract** category, drag **Requires: Body Milestone** anywhere onto the canvas. Don't connect it to anything; requirement nodes work on their own.
2. Set **Milestone** to `Orbit` and **Celestial body** to `Mun`.

The contract is now only offered after the player has orbited the Mun. See [Requirements](Nodes-Requirements) for all the other conditions you can use.

## Step 4: Build the objective chain

1. From **Location**, drag **Landed Vessel** onto the canvas, to the right of Start.
   - Set the location to the **Mun** (a body, not a biome or area).
   - Leave the vessel as **Active Vessel**.
2. Draw an arrow from the **Start** node to **Landed Vessel**.
3. From **Location**, add **Plant Flag**. Set its location to the **Mun**. Draw an arrow from Landed Vessel to it.
4. From **Location**, add **Return Home** (it's a Contract Builder node). Draw an arrow from Plant Flag to it.

Arrows mean "then", so the player must land, then plant a flag, then return home.

![The three objectives connected by arrows from the Start node.](images/tutorial-chain.png)

**Why doesn't taking off undo the landing?** In a chain, every step except the last **locks** once it's done, just as a passed node stays passed in the Mission Builder. Leaving the Mun doesn't "un-land" you.

> The behaviour above is controlled via the 'Once complete' setting within a docked `Objective Options` node; you can specify the following values: Default, LockWhenComplete, KeepUpdating

## Step 5: Pay a bonus for the flag

1. From the **Contract** category, drag **Objective Options** onto the **Plant Flag** node and drop it so it **docks**
   underneath.
2. Set **Reward: funds** to `15000` and **Message when completed** to `A flag on the Mun!`.

That objective now pays 15,000 funds the moment it's done, on top of the contract's own reward.

![Plant Flag with Objective Options docked underneath, and the Objective Options pane showing the funds reward and message.](images/tutorial-objective-options.png)

## Step 6: Add a message at the end

1. From **Utility**, add **Message Inbox**. Draw an arrow from **Return Home** to it.
2. Subject: `Welcome home`. Message: `The flag crew is back. The press loved the photos.`
3. Ensure to tick the `End Node` checkbox on the Message Inbox node (and also on the `Requires: Body Milestone` and `Objective Options` nodes).

An action node *after* an objective happens when that objective completes. Here, that's when the crew returns, which also completes the contract.

## Step 7: Save, validate, export

1. **Save.**
2. Open the **Contract Validation Report**. It should show no errors. You may see notes, for example that a synopsis was generated.
3. Click **Export Contract**. You should see **Contract Exported** with the name `CB_MunFlagRun`.

If this is your first export ever, restart KSP once. See [Getting Started](Getting-Started#7-check-and-export).

## Step 8: Play it

1. Load a career save where you've orbited the Mun. Use a test save, or press Alt+F10 to check which requirements are met.
2. Look for **Mun Flag Run** in Mission Control and accept it.
3. Fly it! The contract window shows the three objectives ticking off in order.

![The accepted contract in the in-flight contracts window, with ladning on the Mun complete and "Plant a flag" in progress.](images/tutorial-in-game.png)

---

## Make it better

Each of these is a small change that teaches a new idea.

### Make one vessel do everything

With **Active Vessel**, each objective is checked against whatever the player is flying. A player could land one craft and plant the flag from another. To insist on one vessel, either:

- Add a **Contract Vessel** node (Contract category) called `Flag Lander`, then pick **Contract vessel: Flag Lander** in the vessel picker of each objective. The first vessel to land becomes the Flag Lander, and later objectives must be done by it. See [Vessel Tracking](Advanced-Vessel-Tracking).
- Or, if the order doesn't matter, put the objectives under an **All Of** group with *Same vessel for all* on.

### Let the player pick the order

Use an **All Of** group (Utility) to let the player plant the flag and take a surface sample in either order. See [Logic, Flow and Timing](Nodes-Logic-and-Flow#all-of).

### Add a time limit

Set **Deadline (days)** in Contract Settings, e.g. `60`. If you only want to limit one part, use a [Countdown](Nodes-Logic-and-Flow#countdown).

### Fail the contract if someone dies

Add a **Kerbal Killed** node connected from Start and set it as a **Fail** end node. See [Failure, Timing and Limits](Advanced-Failure-and-Timing).

### Send it to other moons

Replace the fixed Mun with a **Contract Variable** that picks a body the player has orbited but not landed on. See the **Uncharted Landing** walkthrough in [Template Walkthroughs](Template-Walkthroughs#uncharted-landing-variables).

![The ehancements listed above incorporated into *the Mun Flag Run* contract to convert it into a dynamic *Uncharted Body Flag Run* contract.](images/tutorial-enhanced-contract.png)
