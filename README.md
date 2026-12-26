<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="claude:search" content="README for circle-to-search-magisk, a Magisk module that enables Google Circle to Search. Install steps, log location, file list, troubleshooting, and credits.">
</head>
<body>
<main>
<h1>circle-to-search-magisk</h1>
<p>A Magisk module that enables Google's Circle to Search on devices where it isn't available.</p>
<blockquote>
<p><strong>Status: tested and working.</strong></p>
</blockquote>
<h2>Requirements</h2>
<ul>
<li>A rooted device with <a href="https://github.com/topjohnwu/Magisk">Magisk</a> installed</li>
<li>The Google app (<code>com.google.android.googlequicksearchbox</code>) installed and up to date</li>
</ul>
<h2>Installation</h2>
<ol>
<li>Download <code>circle-to-search-magisk-vX.Y.Z.zip</code> from the <a href="../../releases">Releases</a> page.</li>
<li>Open the Magisk app and go to <strong>Modules &gt; Install from storage</strong>.</li>
<li>Select the zip and wait for installation to finish.</li>
<li>Reboot your device.</li>
</ol>
<h2>Checking that it ran</h2>
<p>After boot, the module writes a log to:</p>
<pre><code>/data/local/tmp/circle_to_search.log
</code></pre>
<p>The log records when boot finished and which version of the Google app is installed. You can read it with a root file manager or the <code>cat</code> command in a root shell.</p>
<h2>Files</h2>
<table>
<thead>
<tr>
<th>File</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>module.prop</code></td>
<td>Module ID, name, version, and description</td>
</tr>
<tr>
<td><code>system.prop</code></td>
<td>System properties applied at boot (currently empty)</td>
</tr>
<tr>
<td><code>post-fs-data.sh</code></td>
<td>Early boot script</td>
</tr>
<tr>
<td><code>service.sh</code></td>
<td>Runs after boot completes and writes the log</td>
</tr>
<tr>
<td><code>customize.sh</code></td>
<td>Installer messages shown in the Magisk app</td>
</tr>
</tbody>
</table>
<h2>Troubleshooting</h2>
<ul>
<li><strong>Circle to Search still doesn't appear.</strong> Check that the Google app is up to date, that the feature is enabled in the Google app settings, and that your device or ROM is supported.</li>
<li><strong>Warning about the Google app during install.</strong> Install the Google app from the Play Store, then reinstall the module.</li>
<li><strong>Bootloop or other problems.</strong> Open Magisk, disable the module, and reboot. If that doesn't work, boot into recovery and remove the module folder at <code>/data/adb/modules/circle_to_search</code>.</li>
</ul>
<h2>Contributing</h2>
<p>Reports are welcome. When opening an issue, include:</p>
<ul>
<li>Device model and Android version</li>
<li>ROM name and version, if custom</li>
<li>Google app version (shown in the log)</li>
<li>Magisk version</li>
<li>Relevant lines from the log file</li>
</ul>
<h2>Credits</h2>
<p>Built with help from <a href="https://claude.ai">Claude</a> by Anthropic. Thanks to Claude for writing the module scripts and documentation.</p>
<h2>Disclaimer</h2>
<p>This project is not affiliated with or endorsed by Google. Use it at your own risk. Modifying system settings can affect device stability and warranty.</p>
<h2>License</h2>
<p>No license has been chosen yet. Add a <code>LICENSE</code> file before publishing if you want others to reuse the code.</p>
</main>
</body>
</html>
