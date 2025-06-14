<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Usage Guide</h1>
<h2>Basic Workflow</h2>
<p>Once the plugin is installed and authorized with Google Tasks, you can use it to manage tasks from either Obsidian or Google Tasks with real-time synchronization.</p>
<h3>1. Writing a Task in Obsidian</h3>
<p>Create tasks using standard markdown syntax with an optional Google Task identifier:</p>
<pre><code class="language-markdown">- [ ] Buy groceries
- [x] Finish report (gtask:abc123:def456)
</code></pre>
<ul>
<li>
<p><code inline="">[ ]</code> indicates an incomplete task</p>
</li>
<li>
<p><code inline="">[x]</code> indicates a completed task</p>
</li>
<li>
<p>The <code inline="">(gtask:...)</code> part is automatically added after syncing to Google Tasks and should not be edited manually</p>
</li>
</ul>
<h3>2. Sending Tasks to Google</h3>
<ul>
<li>
<p>Select the desired line(s) in your note</p>
</li>
<li>
<p>Open the Command Palette (<code inline="">Cmd+P</code> or <code inline="">Ctrl+P</code>)</p>
</li>
<li>
<p>Execute: <code inline="">Turn into Google Task</code></p>
</li>
<li>
<p>A Google Task will be created, and the <code inline="">gtask:</code> ID will be appended</p>
</li>
</ul>
<h3>3. Syncing from Google to Obsidian</h3>
<p>To update tasks from Google Tasks (status or content):</p>
<ul>
<li>
<p>Click the <strong>Sync from Remote</strong> button shown next to a synced task</p>
</li>
<li>
<p>Or, run the command from the palette: <code inline="">Sync All Tasks</code></p>
</li>
</ul>
<p>This will fetch the latest state from Google and update the markdown file.</p>
<h2>Command Palette Shortcuts</h2>

Command Name | Description
-- | --
Turn into Google Task | Creates a Google Task from selected text
Sync from Remote | Updates local task from Google Task
Sync All Tasks | Pulls all changes from Google Tasks


<h2>Tips</h2>
<ul>
<li>
<p>Do not manually change the <code inline="">gtask:</code> ID — it may break sync</p>
</li>
<li>
<p>You can sync tasks in both directions anytime</p>
</li>
<li>
<p>Great for combining daily logs in Obsidian with mobile task management in Google</p>
</li>
</ul>
<h2>Example</h2>
<pre><code class="language-markdown"># Today's Notes

- [ ] Write project proposal
- [ ] Prepare slides for meeting

# Synced Tasks
- [ ] Submit expense report (gtask:8c123ab9def)
- [x] Update resume (gtask:7e443kq9ccx)
</code></pre>
<p>To send “Write project proposal” to Google Tasks:</p>
<ul>
<li>
<p>Select the line</p>
</li>
<li>
<p>Run <code inline="">Turn into Google Task</code></p>
</li>
</ul>
<p>The plugin will handle task creation and syncing automatically.</p></body></html><!--EndFragment-->
</body>
</html>