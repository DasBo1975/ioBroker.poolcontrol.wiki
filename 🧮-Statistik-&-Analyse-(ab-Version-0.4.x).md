<html>
<body>
<!--StartFragment--><p data-start="683" data-end="963">Seit Version <strong data-start="696" data-end="705">0.4.0</strong> verfügt der PoolControl-Adapter über ein eigenständiges Statistik- und Analysesystem.<br data-start="791" data-end="794">
Alle statistischen Daten werden zentral unter dem neuen Hauptordner<br data-start="861" data-end="864">
<strong data-start="864" data-end="881"><code data-start="866" data-end="879">analytics.*</code></strong> gespeichert und sind vollständig persistent (bleiben auch nach Updates erhalten).</p>
<hr data-start="965" data-end="968">
<h2 data-start="970" data-end="993">📂 Strukturübersicht</h2>
<pre class="overflow-visible!" data-start="995" data-end="1264"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>analytics
 └── statistics
      └── temperature
           └── today
                ├── outside
                ├── ground
                ├── surface
                ├── flow
                ├── </span><span><span class="hljs-keyword">return</span></span><span>
                ├── collector
                └── outputs
</span></span></code></div></div></pre>
<p data-start="1266" data-end="1425">Jeder Unterordner repräsentiert einen Temperatursensor, der in der Instanz aktiviert wurde.<br data-start="1357" data-end="1360">
Unter <strong data-start="1366" data-end="1379"><code data-start="1368" data-end="1377">outputs</code></strong> werden zusammengefasste Gesamtwerte abgelegt.</p>
<hr data-start="1427" data-end="1430">
<h2 data-start="1432" data-end="1494">🌡️ Tagesstatistik (analytics.statistics.temperature.today)</h2>
<p data-start="1496" data-end="1609">Die Tagesstatistik wird automatisch geführt und speichert alle relevanten Temperaturdaten<br data-start="1585" data-end="1588">
der aktiven Sensoren.</p>
<p data-start="1611" data-end="1638"><strong data-start="1611" data-end="1638">Datenpunkte pro Sensor:</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Datenpunkt | Beschreibung | Beispiel
-- | -- | --
temp_min | Niedrigste gemessene Temperatur | 18.2 °C
temp_max | Höchste gemessene Temperatur | 25.6 °C
temp_avg | Durchschnittstemperatur des Tages | 22.3 °C
temp_min_time | Zeitpunkt des Minimums | 08:12
temp_max_time | Zeitpunkt des Maximums | 15:47
data_points_count | Anzahl eingegangener Messwerte | 96
last_update | Letzter Aktualisierungszeitpunkt | 18:05
summary_json | JSON-Zusammenfassung des Sensors | {"min":18.2,"max":25.6,"avg":22.3}
summary_html | HTML-Darstellung für VIS | <div><b>Min:</b>18.2 °C…</div>

</div></div>
<hr data-start="4057" data-end="4060">
<h2 data-start="4062" data-end="4076">📝 Hinweise</h2>
<ul data-start="4078" data-end="4329">
<li data-start="4078" data-end="4157">
<p data-start="4080" data-end="4157">Dieses System arbeitet nur, wenn mindestens ein Temperatursensor aktiv ist.</p>
</li>
<li data-start="4158" data-end="4231">
<p data-start="4160" data-end="4231">Alle Werte sind <strong data-start="4176" data-end="4189">read-only</strong> (<code data-start="4191" data-end="4204">write:false</code>) und dienen der Analyse.</p>
</li>
<li data-start="4232" data-end="4329">
<p data-start="4234" data-end="4329">Für Visualisierungen (VIS1 / VIS2) können die JSON- oder HTML-Ausgaben direkt verwendet werden.</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>