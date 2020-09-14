<article class="post-187 post type-post status-publish format-standard hentry category-wordpress tag-linux tag-ubuntu tag-vscode tag-windows">
			
			<header class="entry-header section-inner">
				<h1 class="entry-title">Install WordPress on Windows Subsystem for Linux</h1>
					<div class="meta">
						<span class="posted-on">Updated: <a href="https://mkaz.blog/wordpress/install-wordpress-on-windows-subsystem-for-linux/" rel="bookmark"><time class="entry-date updated" datetime="2020-02-07T05:55:02-08:00">February 7, 2020</time></a></span>
													<span>
								In <a href="https://mkaz.blog/category/wordpress/" rel="category tag">WordPress</a>							</span>
											</div>
							</header>

			<div class="entry-content section-inner">
				
<p>With the latest Creative Update on Windows you can run a full Linux environment, without the need of a virtual machine or other container system. It’s Linux on Windows, and it is pretty nice.</p>



<p>The following instructions are how to setup WordPress on Windows Subsystem for Linux (WSL), it also sometimes called Bash on Windows, but that can be confusing since there are bash shells that do run on Windows without the full Ubuntu/Linux environment.</p>



<h3>Enable Windows Subsystem for Linux</h3>



<p>First, you need to enable WSL. The <a href="https://msdn.microsoft.com/en-us/commandline/wsl/install_guide">Microsoft Installation Guide</a> covers everything you need, so I’ll just give the high level.</p>



<ol>
    <li>You must be running 64-bit Windows 10 with Creators Update (April 2017)</li>
    <li>Turn on Developer mode in <code>Settings -&gt; Update &amp; Security -&gt; For developers</code></li>
    <li>Search <code>Turn Windows Features On or Off</code> from Start Menu and enable Windows Subsystem for Linux</li>
    <li>From Powershell, run the command<br>
        <code>Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux</code><br>

    </li>
    <li>
        Reboot when prompted
    </li>
    <li>Run <code>bash</code> from Powershell which will prompt to install Ubuntu</li>
    <li>After install a shortcut will show in Start Menu, you can launch from there</li>
</ol>



<p>This gives you a full Ubuntu Linux environment, you can run just about everything there (non-GUI apps).</p>



<hr class="wp-block-separator">



<p>The instructions are similar to how you would setup WordPress on any normal Linux. Launch into the Ubuntu environment.</p>



<h3>Install Packages</h3>



<p>Install mysql, php, and apache packages.</p>



<pre class="wp-block-code  language-bash"><code lang="bash" class=" (shell)  language-bash"><span class="token function">sudo</span> <span class="token function">apt-get</span> -y <span class="token function">install</span> mysql-client mysql-server
<span class="token function">sudo</span> <span class="token function">apt-get</span> -y <span class="token function">install</span> php7.0 php7.0-cli php7.0-common php7.0-curl php7.0-mysql php7.0-mcrypt php7.0-json php-mbstring
<span class="token function">sudo</span> <span class="token function">apt-get</span> -y <span class="token function">install</span> apache2 libapache2-mod-php 

<span class="token comment"># enable modules</span>
<span class="token function">sudo</span> a2enmod rewrite expires vhost_alias </code></pre>



<h3>Setup WordPress</h3>



<p>The easiest way (for me) to install and keep WordPress up-to-date is using the <a href="http://wp-cli.org/">wp-cli</a> command-line tool. Here’s the quick install, see their site for full details.</p>



<pre class="wp-block-code  language-bash"><code lang="bash" class=" (shell)  language-bash"><span class="token function">wget</span> https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
<span class="token function">chmod</span> +x wp-cli.phar
<span class="token function">mv</span> wp-cli.phar ~/bin/wp
</code></pre>



<p>This assumes you have a $HOME/bin directory and it is in your path.</p>



<p>I want to be able to develop using Windows applications, but want the code to be accessible in Linux, so I install at one of the drive mount points. I have a secondary drive (D:) so my mount point on WSL is <code>/mnt/d/</code></p>



<p>My install location is: <code>/mnt/d/src/wpdev</code></p>



<p>Install WordPress with wp-cli is as easy as:</p>



<ol>
    <li><code>mkdir -p /mnt/d/src/wpdev</code></li>
    <li><code>cd /mnt/d/src/wpdev</code></li>
    <li><code>wp core install</code></li>
</ol>



<p>Now everything is installed, just need to configure up all the bits:</p>



<h3>Configure</h3>



<h4>Apache</h4>



<p>Windows needs to listen to Linux on a different port than 80, so edit <code>/etc/apache2/ports.conf</code> and add a Listen to line, I use port 8888</p>



<pre class="wp-block-code"><code class="">Listen 8888</code></pre>



<p>Add a VirtualHost, I simply add it to <code>/etc/apache2/sites-available/000-default.conf</code> but if you want to create extra files and symlinks, you can add it as its own config file per site.</p>



<pre class="wp-block-code"><code class="">&lt;VirtualHost *:8888&gt;
    ServerName wpdev.local
    DocumentRoot /mnt/d/src/wpdev
    &lt;Directory /mnt/d/src/wpdev&gt;
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    &lt;/Directory&gt;
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
&lt;/VirtualHost&gt;</code></pre>



<p>Start Apache using: <code>sudo service apache2 start</code></p>



<h4>MySQL</h4>



<p>No extra config should be necessary for MySQL.<br> Start mysql using: <code>sudo service mysql start</code></p>



<p>You can test connecting to mysql using: <code>mysql -u root -p</code><br> Use the password you created during install.</p>



<p>Create your WordPress database: <code>mysqladmin -u root -p create wpdev</code></p>



<h4>Configure WordPress</h4>



<pre class="wp-block-code"><code class="">cd /mnt/d/src/wpdev
cp wp-config-sample.php wp-config.php</code></pre>



<p>Edit <code>wp-config.php</code> filling in your database parameters, I simply use <code>root</code> db user since this is a development environment and only running locally.</p>



<p>The last piece is you need to update your hosts file, I add it on both Windows Subsystem for Linux and on Windows, so I can access it from either, though there is no GUI environment on Linux, it still can be helpful.</p>



<p>On Linux edit <code>/etc/hosts</code> and add <code>127.0.0.1   wpdev.local</code></p>



<p>On Windows, run Notepad as Administrator (right-click in Start Menu) and add the same line to hosts file located at <code>C:\Windows\System32\drivers\etc\</code></p>



<pre class="wp-block-code"><code class="">127.0.0.1  wpdev.local</code></pre>



<p>Now cross your fingers and everything should be working, go to your browser in Windows and load: <code>http://wpdev.local:8888/</code> and it should start the WordPress setup, create your account and you’re off and running.</p>



<h3>Develop on Windows</h3>



<p>You need to keep the Bash on Ubuntu window running, the Linux environment shuts down if you don’t have it open and the services won’t continue running.</p>



<p>Also, each time you launch WSL, you need to start up Apache + MySQL – a minor annoyance but I always have WSL running since I use it so much, not too big of a deal. There is probably a way to start them via .bashrc or something, but I have aliases setup so its quick and easy to start. The init process doesn’t appear to be the same so the standard scripts don’t quite work.</p>



<p>I do most of my editing and work on Windows using Visual Studio Code, so I access <code>D:\src\wpdev</code> directly from Windows. The files are shared, so it’s not a problem.</p>



<p>I tend to just use the command-line in Linux for git and anything else.</p>



<h4>Working with Visual Studio Code</h4>



<p>If you do want to use the terminal in Visual Studio Code, note it does not run in Linux, you need Windows native commands. Also to get linting, git, and other things setup properly in VSCode you’ll need to install the native packages. I also do full Javascript development this way so do have the basics installed:</p>



<p>Git &amp; Bash: <a href="https://git-scm.com/downloads">https://git-scm.com/downloads</a><br> PHP: <a href="http://windows.php.net/download/">http://windows.php.net/download/</a><br> Node: <a href="https://nodejs.org/en/download/">https://nodejs.org/en/download/</a></p>



<p>Once installed you can configure Visual Studio Code Terminal to use Bash instead of Powershell, and set the PHP executable where you extract it to:</p>



<pre class="wp-block-code"><code class="">"terminal.integrated.shell.windows": "C:\\Program Files\\Git\\bin\\bash.exe",
"php.validate.executablePath": "C:\\bin\\php\\php.exe",
</code></pre>



<h3>Summary</h3>



<p>I hope this helps, I wrote this after the fact and already had everything setup, so haven’t done a full clean run through, so hopefully I didn’t miss any crucial steps, please let me know if you hit a snag.</p>
			</div>

			
				<div class="meta bottom section-inner">
					<p class="tags"> #<a href="https://mkaz.blog/tag/linux/" rel="tag">linux</a> #<a href="https://mkaz.blog/tag/ubuntu/" rel="tag">ubuntu</a> #<a href="https://mkaz.blog/tag/vscode/" rel="tag">vscode</a> #<a href="https://mkaz.blog/tag/windows/" rel="tag">windows</a> </p>
				</div> <!-- .meta -->

				
				<div class="post-pagination section-inner">

					<div class="previous-post">
													<a href="https://mkaz.blog/sports/nba-draft-positions/" rel="prev"><span>NBA Draft Positions</span></a>											</div>

					<div class="next-post">
													<a href="https://mkaz.blog/life/book-review-creativity-inc/" rel="next"><span>Book Review: Creativity, Inc.</span></a>											</div>

				</div><!-- .post-pagination -->

			
		

					<footer class="site-footer section-inner">
				<p class="copyright">© 2020 <a href="https://mkaz.blog" class="site-name">mkaz.blog</a></p>
			</footer>

		</article>