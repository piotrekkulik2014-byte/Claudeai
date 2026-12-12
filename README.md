# Claudeai
1. rozpakuj zipa.

2. uruchom terminal i wklej:
   cd ~/Downloads/"Claude Bot-darwin-arm64"
xattr -cr .
cp -R "Claude Bot.app" /Applications/
xattr -cr "/Applications/Claude Bot.app"
codesign --force --deep --sign - "/Applications/Claude Bot.app"
open "/Applications/Claude Bot.app"

3. postepuj zgodnie z instrukcjami
