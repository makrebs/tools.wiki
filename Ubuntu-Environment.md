# Tools
<pre><code>sudo apt-get install indicator-multiload terminator
</code></pre>
# Modify Bash
Copy the file by CLI
<pre><code>curl https://raw.githubusercontent.com/git/git/master/contrib/completion/git-prompt.sh -o ~/.git-prompt.sh
</code></pre>

In the `~/.bashrc` file, add
<pre><code># Load in the git branch prompt script.
source ~/.git-prompt.sh
PS1='\[\033[01;32m\]\u@\h\[\033[01;34m\] \w\[\033[01;33m\]$(__git_ps1)\[\033[01;34m\] \$\[\033[00m\] '
</code></pre>

