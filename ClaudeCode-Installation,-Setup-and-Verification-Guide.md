# Claude Code — installation and verification

For the Blueprint Template Sanitization work. Covers Windows and Mac.

Allow about 15 minutes. If you get stuck, the troubleshooting section at the end
covers everything we have actually hit so far.

---

## A note on names

The tool is called **Claude Code**. The command you type is **`claude`**, in
lower case. There is no `claude-code` command.

It is a different thing from the Claude website and from Cowork. Claude Code
runs on your own machine and edits files in your repo directly.

---

## 1. Install

### Windows

Open **PowerShell** — not CMD. Your prompt shows `PS C:\Users\you>` in
PowerShell, and `C:\Users\you>` without the `PS` in CMD. You do not need to run
as Administrator.

```powershell
irm https://claude.ai/install.ps1 | iex
```

**It prints nothing while it downloads.** That looks like it has hung. It has
not. Wait for it to finish.

If you see `'irm' is not recognized as an internal or external command`, you are
in CMD rather than PowerShell. Either switch, or use the CMD version:

```
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

### Mac

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

---

## 2. Close the terminal and open a new one

PATH only updates in new terminal sessions.

**If you are using the terminal inside VS Code, restart VS Code itself** — not
just the terminal panel. A new terminal tab inside VS Code inherits the
environment from the VS Code process, which started before you installed, so it
still has the old PATH. This catches almost everyone.

The same applies to a Windows Terminal window that was already open.

---

## 3. Verify

```powershell
claude --version
```

You should see something like `2.1.211 (Claude Code)`.

If this fails, go to **Troubleshooting** below. Do not restart your PC — that is
rarely the problem and it wastes ten minutes.

Then run the fuller check:

```powershell
claude doctor
```

This reports installation health and settings without starting a session. If
something is wrong it usually names the fix.

---

## 4. Sign in

**1.** In a terminal, type `claude` and press Enter.

**2.** A browser window opens. If it does not open by itself, press `c` to copy
the login URL, then paste it into your browser.

**3.** Choose **Claude for Teams or Enterprise**, and sign in with your MindFire
claude.ai account — the one you were invited to.

> **Do not choose Claude Console.** That is the API-billing route. It meters per
> token against a Console organisation instead of drawing on the company plan.
> This is the one place in the login flow where the wrong choice costs money.

**4.** The terminal shows `Login successful`. Press Enter.

**5.** Check it worked:

```powershell
/status
```

Type that at the Claude Code prompt, not in PowerShell. It shows which
credential is in use, with the organisation and email.

### If the browser shows a code instead of returning to the terminal

Paste the code at the `Paste code here if prompted` prompt. This happens when
the browser cannot reach Claude Code's local callback, which is normal over SSH
or in WSL.

### If you have ANTHROPIC_API_KEY set

Claude Code will ask whether to use it, and once approved an API key takes
precedence over your subscription — so you would quietly be on API billing.

Check before you sign in:

```powershell
$env:ANTHROPIC_API_KEY
```

If anything comes back, clear it:

```powershell
Remove-Item Env:\ANTHROPIC_API_KEY
```

Then sign in, and confirm with `/status`.

### Other login commands

| Command | What it does |
|---|---|
| `/status` | Which credential is active, plus organisation and email |
| `/login` | Sign in again, renew, or switch account |
| `/logout` | Sign out |

Logins expire. You get a warning three days beforehand — run `/login` to renew.

If sign-in fails, do not work around it. Tell Kushal; it is a seat question.

---

## 5. Install Git for Windows

Technically optional, but do it.

Download from [git-scm.com/downloads/win](https://git-scm.com/downloads/win) and
install with the defaults.

Without it, Claude Code uses PowerShell to run commands. With it, the agent gets
a Bash shell, which is what most instructions and examples assume. It also gives
you Git itself, which you need for the repo.

On Mac, run `git --version` and accept the prompt if it offers to install.

---

## Troubleshooting

### `claude --version` says the command is not recognised

Work through these in order. Stop when one works.

**1. Check the binary is actually there**

```powershell
Test-Path "$env:USERPROFILE\.local\bin\claude.exe"
```

- `False` → the install did not complete. Because the installer prints nothing,
  a silent failure looks exactly like success. Run it again and watch for an
  error.
- `True` → the install worked. It is a PATH problem. Continue.

**2. Run it directly**

```powershell
& "$env:USERPROFILE\.local\bin\claude.exe" --version
```

If this prints a version, the binary is fine and only PATH is wrong.

**3. Restart VS Code**

If you are in VS Code's terminal, this is the most likely cause. See step 2
above. Close VS Code completely and reopen it.

**4. Add it to PATH yourself**

Test it for the current session first:

```powershell
$env:PATH = "$env:USERPROFILE\.local\bin;$env:PATH"
claude --version
```

If that works, make it permanent:

```powershell
[Environment]::SetEnvironmentVariable(
  "PATH",
  "$([Environment]::GetEnvironmentVariable('PATH','User'));$env:USERPROFILE\.local\bin",
  "User")
```

Then open a fresh terminal and check again.

### Other problems

| Problem | What to do |
|---|---|
| The install command fails with an error | Run `claude doctor` if it installed at all. Otherwise send Kushal the exact error text. |
| `claude doctor` reports a problem | It usually names the fix. If it does not, send the output to Kushal. |
| Sign-in fails | Do not work around it. Tell Kushal — it is a seat question, not a you question. |
| It worked yesterday and not today | Native installs update themselves in the background. Run `claude doctor` to see the last update result. |

---

## What good looks like

All four of these should work before you move on:

```powershell
claude --version      # prints a version number
claude doctor         # no problems reported
                      # and /status inside Claude Code shows your MindFire account
git --version         # prints a version number
node -v               # v22 or newer
```

When all four pass, carry on with the rest of the pre-work task list.

---

*Source: [Claude Code setup documentation](https://code.claude.com/docs/en/setup).
The troubleshooting section is from what we have actually hit — add to it when
you find something new.*
