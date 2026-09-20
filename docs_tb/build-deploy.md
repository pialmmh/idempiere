# Build / Hot-Deploy / Restart

The customizations live in **one OSGi bundle** (`org.adempiere.ui.zk`) — exploded
plugin format inside the running iDempiere p2 product directory.

```
$IDEMPIERE_HOME = /home/mustafa/telcobright-projects/idempiere/idempiere-server
$PRODUCT        = $IDEMPIERE_HOME/org.idempiere.p2/target/products/org.adempiere.server.product/linux/gtk/x86_64
$PLUG           = $PRODUCT/plugins/org.adempiere.ui.zk_12.0.0.202604232149
```

## Why we don't run a full Tycho build

The repo is a **shallow clone** (depth=1) and Tycho's target-platform resolver wants
the upstream parent commits + downloaded p2 metadata. Running a full
`mvn -pl org.adempiere.ui.zk -am package` triggers ~hundreds of MB of downloads from
multiple Maven mirrors and a target-platform resolution that has been brittle.

The fast path: **`javac` directly against the deployed plugin's bundle JARs as classpath**,
then drop the resulting `.class` files into the exploded plugin folder.

## Build classpath file (one-time)

```bash
SRC=/home/mustafa/telcobright-projects/idempiere/idempiere-server
PLUGINS=$PRODUCT/plugins
{
  find $SRC -maxdepth 3 -path '*/target/classes' -type d
  find $PLUGINS -maxdepth 1 -name "*.jar"
  find $PLUGINS -mindepth 1 -maxdepth 1 -type d            # exploded bundles
  find $PLUGINS -mindepth 2 -name "*.jar"                  # nested libs
} | sort -u | paste -sd: > /tmp/idempiere-cp.txt
```

(You only need to regenerate `/tmp/idempiere-cp.txt` if iDempiere's plugin set changes.)

## Compile + deploy a single edited file

```bash
SRC=/home/mustafa/telcobright-projects/idempiere/idempiere-server
PLUG=$PRODUCT/plugins/org.adempiere.ui.zk_12.0.0.202604232149
EDITED=$SRC/org.adempiere.ui.zk/WEB-INF/src/org/adempiere/webui/adwindow/ADTabpanel.java   # example

mkdir -p /tmp/idempiere-build && rm -rf /tmp/idempiere-build/*
{
  printf -- '-d /tmp/idempiere-build\n'
  printf -- '--release 17\n'
  printf -- '-g\n'
  printf -- '-encoding UTF-8\n'
  printf -- '-cp '
  cat /tmp/idempiere-cp.txt
  echo ""
  echo "$EDITED"
} > /tmp/idempiere-args.txt

export JAVA_HOME=/home/mustafa/.sdkman/candidates/java/17.0.16-librca
$JAVA_HOME/bin/javac @/tmp/idempiere-args.txt 2>&1 | tail -10
```

If `tail` shows nothing → compile succeeded. If errors → fix and retry.

Deploy (replace ALL inner classes — file might have anonymous/lambda classes that change
on edit):

```bash
CLS_BASE=org/adempiere/webui/adwindow/ADTabpanel        # base name (no .class, no inner suffix)
rm -f $PLUG/$CLS_BASE*.class
cp /tmp/idempiere-build/$CLS_BASE*.class $PLUG/$(dirname $CLS_BASE)/
# also keep src/target/classes consistent for IDE
cp /tmp/idempiere-build/$CLS_BASE*.class $SRC/org.adempiere.ui.zk/target/classes/$(dirname $CLS_BASE)/
```

For multi-file edits, repeat the inner block per file.

## Restart iDempiere

OSGi caches resolved bundle classes; safe path is a full restart.

```bash
JPID=$(pgrep -f "org.adempiere.server.application" | head -1)
SHPID=$(ps -ef | grep "idempiere-server.sh" | grep -v grep | awk '{print $2}' | head -1)
kill -TERM $SHPID $JPID; sleep 5
ps -p $JPID >/dev/null 2>&1 && kill -KILL $SHPID $JPID && sleep 2

cd $PRODUCT
nohup ./idempiere-server.sh > /tmp/idempiere-restart.log 2>&1 &

# wait for port
until ss -ltn | grep -q ':7079 '; do sleep 2; done
echo "PORT 7079 UP $(date +%T)"
curl -s -o /dev/null -w "HTTP %{http_code}\n" http://localhost:7079/webui/index.zul
```

Cold-start to HTTP 200 is typically ~30–45 seconds.

## Browser test

1. Hard refresh — `Ctrl+Shift+R` (or close the iDempiere tab and reopen).
2. Login: `SuperUser` / `System` → `GardenWorld` / `GardenWorld Admin`.
3. Sanity check: open Product from the menu — should land on grid.
   Click pencil/dblclick a row — should open a new desktop tab `Product: <name>`
   with `[Product | Substitute | Related | …]` strip on top.

## Rollback (revert a single class)

The deploy script makes timestamped backups under `/tmp/idempiere-class-backup-<unix-ts>/`.
To revert:

```bash
TS=<timestamp>
cp /tmp/idempiere-class-backup-$TS/<file>*.class $PLUG/<package-path>/
# restart
```

Or restore the file from `git`:
```bash
cd $SRC
git checkout HEAD -- org.adempiere.ui.zk/WEB-INF/src/<path>
```
then re-compile + re-deploy.

## OSGi console (advanced debugging)

iDempiere exposes Equinox's Gogo console on `localhost:12612`. Useful commands:

```bash
{ echo "ss org.adempiere.ui.zk"; sleep 1; echo "disconnect"; } \
  | timeout 8 telnet localhost 12612
```
- `ss <symbolicName>` → bundle id + state.
- `bundle <id>` → headers, location, registered services.
- `headers <id>` → manifest.

For class-load errors, the `headers` of `org.adempiere.ui.zk` and the
`Bundle-ClassPath` line tell you whether the bundle classloader can find your `.class`.

## Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `NoClassDefFoundError: org/.../X` after restart | `.class` file missing — compile silently failed (bash `&&` swallowed) | Re-run compile, watch for errors |
| `UnsupportedOperationException: readonly` on `Center.setVisible()` | ZK Borderlayout regions reject `setVisible(boolean)` | Use CSS `display:none` via `setStyle`, or toggle children instead |
| OSGi loads the OLD class even after deploy | Server didn't actually restart, or the `.class` was copied to wrong path | Verify mtime on `$PLUG/<path>/X.class` newer than process start time |
| `_OpenedAsDetail` flag never seen | Set it BEFORE `ADWindow` construction, not after | Done in `TabbedDesktop.openWindow` based on `query!=null` OR `_ForceOpenAsDetail` session flag |
| Auto-switch to form view doesn't fire on detail open | Document windows fire data events differently | Call `ADTabpanel.forceFormView()` unconditionally in detail mode |

## Java version

iDempiere 12 builds and runs against Java 17 (BellSoft Liberica via sdkman). All
`javac` invocations above use `--release 17`. Do **not** use Java 21 here — iDempiere's
target platform pins JavaSE-17.
