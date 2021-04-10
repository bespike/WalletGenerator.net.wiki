<p>Here is how to add a new currency to WalletGenerator. This how-to is sufficiently detailed that you don't need to be a developer to follow it.</p>
<p>Why should you do that ? We are not a company, just two regular guys having fun on a side project. We have a regular job and it's not always easy to find time to work on it. As you will see, it's not that technical, but time consuming. Also, if we spend less time on adding new currencies, we will be able to spend it on new features.</p>
<p>Before starting, keep in mind that there is some currency that we cannot support. If the developers made some change in the address format, we won’t hack the crypto core of the project and take the risk to tamper the security of the others currencies. At least the following cannot be supported:</p>
<ul>
<li>GroestlCoin: use the Grøstl hash instead of SHA-256 for the checksum in the address</li>
</ul>
<h2>
<a id="user-content-step-one-download-a-local-copy-of-the-website" class="anchor" href="#step-one-download-a-local-copy-of-the-website" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step one: download a local copy of the website</h2>
<p>Download <a href="https://github.com/bespike/WalletGenerator/archive/master.zip">https://github.com/bespike/WalletGenerator/archive/master.zip</a>, extract it on your disk and open index.html with your browser.</p>
<h2>
<a id="user-content-step-two-find-the-prefixes-for-the-address-format-of-your-currency" class="anchor" href="#step-two-find-the-prefixes-for-the-address-format-of-your-currency" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step two: Find the prefixes for the address format of your currency</h2>
<p>Each currency use a specific prefix in both public address and WIF private key as a marker of validity of the address. We need to find them to generate valid wallet for your currency. You could find those directly in the source code of software wallet, but it's easier to extract them from actual addresses. If you are curious, you can find more details here: <a href="https://en.bitcoin.it/wiki/Technical_background_of_version_1_Bitcoin_addresses" rel="nofollow">https://en.bitcoin.it/wiki/Technical_background_of_version_1_Bitcoin_addresses</a></p>
<ol>
<li>Download and run a wallet software for your currency</li>
<li>Copy a public address (usually in the "receive" tab)</li>
<li>Go to <a href="https://bespike.github.io/WalletGenerator/" rel="nofollow">https://bespike.github.io/WalletGenerator/</a> or your local copy and open the development tools (usually F12) and go to the javascript console.</li>
<li>Run the following command with the address you just copied:
<code>"0x"+Bitcoin.Address.decodeString('EL8BVcPpt8nLi56p9dFKRwTuZ6teBUKDeD')[0].toString(16)</code>
You should get a hexadecimal number like 0x1e. This is the <strong>network version</strong>.</li>
</ol>
<blockquote>
<p>If you get an error, you can try <code>Bitcoin.Address.decodeString('EL8BVcPpt8nLi56p9dFKRwTuZ6teBUKDeD').slice(0, -20).map(x =&gt; "0x"+ x.toString(16))</code>. Some currencies like ZCash use two number instead of one. In this case you should use both number like this:<code>[0x1c,0xb8]</code>. If you still have an error there is probably some changes in the address format and we won't be able to support it.</p>
</blockquote>
<ol start="5">
<li>Now, we will need a private key in Wallet Import Format (WIF). Go to your software wallet and find the console (usually in the Debug window). Now run the following command with your own public address:
<code>dumpprivkey EL8BVcPpt8nLi56p9dFKRwTuZ6teBUKDeD</code>
This is you private key.</li>
<li>Go back to the javascript console on the website and run the following command with your private key:
<code>"0x"+Bitcoin.Base58.decode("6K2S1XZ2iAagtfMCMcp3PtuwiS2fAyvA9LfpaCYQGtjALCMaVbi")[0].toString(16)</code>
This is the <strong>private key prefix</strong>. Again, an error means "won't support".</li>
</ol>
<h2>
<a id="user-content-step-three-find-a-good-logo" class="anchor" href="#step-three-find-a-good-logo" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step three: Find a good logo</h2>
<p>Find a good logo for your coin and resize it to 300x300 pixels. Save it as a PNG file and copy it in the <em>logos</em> directory. It's filename should be currency.png, all lowercase (ex: dogecoin.png).</p>
<h2>
<a id="user-content-step-four-choose-a-design" class="anchor" href="#step-four-choose-a-design" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step four: Choose a design</h2>
<p>There is already a bunch of design variation in the <em>wallets</em> directory. Choose one and copy it with the same name as the logo file. You can also go for your own design.</p>
<h2>
<a id="user-content-step-five-assemble-the-pieces" class="anchor" href="#step-five-assemble-the-pieces" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step five: Assemble the pieces</h2>
<p>You can now edit the <em>src/janin.currency.js</em> file and add your currency in the janin.currencies array at the end of the file, in the good alphabetical position:
<code>janin.currency.createCurrency ("MyAwesomeCurrency",0x1e, 0x9e, "", "" , ""),</code></p>
<p>The first parameter is the name of your currency (it should be the same as the filenames you used, but capitalized as you like).
The second parameter is the <strong>network version</strong> you found earlier.
The third parameter is the <strong>private key prefix</strong> you found earlier.
Let the other parameters blank for now.</p>
<p>You now need to build the website. If you have grunt (<a href="http://gruntjs.com/" rel="nofollow">http://gruntjs.com/</a>) installed, you can just run the <code>grunt</code> command. Otherwise, you can copy your code line directly in the root <em>index.html</em> file in the same position (beware, it's a big file, find your way with Ctrl+F "createCurrency").</p>
<h2>
<a id="user-content-step-six-find-the-two-other-values" class="anchor" href="#step-six-find-the-two-other-values" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step six: Find the two other values.</h2>
<p>If you reload the website, you should already see your currency as supported and generate wallet, but we need to find the parameters 3 and 4. They are the first letter of a WIF address in classic and compressed format.</p>
<ol>
<li>Go the Bulk wallet tab and generate a series (at least 100) of classic addresses (don't check "Compressed addresses?").</li>
<li>Look at the first letter of the generated private keys (third column). If it's always the same letter, this is your third parameter (ex: "6"). If there is two different letter, enclose them in brackets (ex: "[LK]"). This is case sensitive.</li>
<li>Do the same after checking "Compressed addresses?". This is the fourth parameter.</li>
<li>Complete your two lines of code in <em>src/janin.currency.js</em> and <em>index.html</em> with those values.</li>
</ol>
<h2>
<a id="user-content-step-seven-the-donation-address" class="anchor" href="#step-seven-the-donation-address" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step seven: The donation address</h2>
<p>The last parameter is the donation address for this currency. Since you just did the work, why not use your own ? If you wan to support WalletGenerator.net, you can also leave that blank and we will add one ourselves.</p>
<h2>
<a id="user-content-step-eight-test-that" class="anchor" href="#step-eight-test-that" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step eight: Test that</h2>
<p>To validate all that, we need to check that everything went fine and that generated addresses are correctly imported in a software wallet.</p>
<ol>
<li>Generate a couple of public address and private key in your new website</li>
<li>Go to the console of your software wallet and run the following command with your new private key:
<code>importprivkey 6Kkv52j7sk7eZ2ZezFqwCfFuccU7ouMdfYQcGCYuaFHtETow8nC</code>
</li>
<li>Check in the UI that the corresponding public address appears correctly</li>
<li>Repeat that with a few addresses. If no error appears and all addresses match, all is well, nicely done !</li>
</ol>
<h2>
<a id="user-content-step-nine-send-us-all-that-for-inclusion" class="anchor" href="#step-nine-send-us-all-that-for-inclusion" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step nine: Send us all that for inclusion</h2>
<p>If you know your way with git and Github, we prefer a pull-request. Otherwise, you can send us (<a href="mailto:ben.wilson@benjamin-wilson.co.uk">ben.wilson@benjamin-wilson.co.uk</a>) your logo, wallet and line of code. We will add that in the live website ASAP.</p>