My background's wikipedia, I really support flexible collaboration between strangers.

I aim to be the **most-welcoming, and least-pedantic** maintainer I can be. 

Software is daunting enough.

Contributing on github should be a `light, easy, non-scary` thing to do.

<h3> 1) Got an idea? - Click the fork button:</h3>
<table>
  <tr>
    <td>
      <img src="https://user-images.githubusercontent.com/399657/53581201-1efd1800-3b4b-11e9-9abc-ed5c94ad6013.png"/>
    </td>
    <td>
      <div>that copies the project to your personal github,</div>
      <div>where you can make whatever changes you want.</div>
    </td>
  </tr>
</table>

<h3> 2) Download it onto your computer:</h3>
Github calls this <b>a clone</b>, I'm not sure why.
<img src="https://user-images.githubusercontent.com/399657/53584789-66d36d80-3b52-11e9-9fe3-ce3e1d91b25f.png"/>
<table>
  <tr>
    <td>
      <i>get your link from this button:</i>
      <img src="https://user-images.githubusercontent.com/399657/53583091-d182aa00-3b4e-11e9-87fb-09a65f6cec41.png"/>
    </td>
    <td>
      <div>you'll need to have git, and maybe <a href="https://help.github.com/en/articles/creating-a-personal-access-token-for-the-command-line">some github tokens</a> setup</div>
      <div>but now you're able to see it on your computer</div>
    </td>
  </tr>
</table>


<h3> 3) Get it running:</h3>
ideally this is very simple.
<table>
  <tr>
    <td>
      <img src="https://user-images.githubusercontent.com/399657/53584577-ea408f00-3b51-11e9-8d94-97628d1e064c.png"/>
    </td>
    <td>
      <p>this will download the random things your computer needs to run</p>
      <p>(you'll need <b>npm</b> installed - but that's <a href="https://www.npmjs.com/get-npm">pretty easy</a>)</p>
      <p>this actually works pretty well usually.</p>
    </td>
  </tr>
</table>


<h3> 4) Run the tests:</h3>
you don't have to do this, but sometimes it's nice to see the green dots:
<table>
  <tr>
    <td>
      <img src="https://user-images.githubusercontent.com/399657/53585273-84550700-3b53-11e9-85f4-c2542e35c1ab.png"/>
    </td>
    <td>
      <div>😎</div>
    </td>
  </tr>
</table>

<h3> 5) Goof-around:</h3>
<div>you can change things, and run it again. </div>
<ul>
<div>try <code>npm run start</code> or <code>npm run watch</code>.</div>
<i>(People tuck these commands inside of the <kbd>./package.json</kbd> file.)</i>
</ul>
<table>
  <tr>
    <td>
      <img src="https://user-images.githubusercontent.com/399657/53587944-afdaf000-3b59-11e9-827e-2d882f7522e8.png"/>
    </td>
    <td>
      <p><code>git status</code> shows the changes you've made</p>
      <p><code>git diff</code> shows it in more detail</p>
    </td>
  </tr>
</table>

<h3> 6) Commit your changes:</h3>
add edits to your repo with a <b>commit</b> (not as scary as it sounds!)
<table>
  <tr>
    <td>
      <img src="https://user-images.githubusercontent.com/399657/53597959-7ada9780-3b71-11e9-8c19-0015ecf10f98.png"/>
    </td>
    <td>
    <p><b>git add</b> any changed files</p>
    <p><b>git commit</b>  - add a small message</p>
    <p><b>git push</b> - upload it to github</p>
    </td>
  </tr>
</table>
<h4 align="center"> - try not to add things you didn't mean to here. - </h4>
<div align="center">(It's a pain to un-commit things)</div>

<p></p>

<h3> 7) Make a pull request:</h3>
kindly offer to put your changes back into the main codebase:
<table>
  <tr>
    <td>
      <img src="https://user-images.githubusercontent.com/399657/53588778-c2562900-3b5b-11e9-849c-db2e861e1d7e.png"/>
    </td>
    <td>
      <p>github does a pretty-good job at this.</p>
      <p>say hello! explain your changes a little bit.</p>
    </td>
  </tr>
</table>

If it's a big change, or you're going to be adding new features, you may want to <i>open an issue</i> to chat about it first.

<ul>
 <li>sometimes there are concerns, or discussions to have.</li>
 <li>sometimes maintainers have automatic tests that run during a pull request.</li>
 <li>some maintainers ignore good Pull Requests, which is rude. (It sometimes happens!)</li>
 <li>maintainers have a hard job.</li>
</ul>
don't let that bother you.

---
<h3> Helpful advice </h3>

* best to ensure the tests are still passing, after you've made your changes

* <b>Bonus points</b> for adding more tests, for the new stuff you're adding.

* to change your PR, you can simply do another <b>commit+push</b>, it appears automatically.

* try to keep your Pull Request small, so it's easy to review.

* sometimes your editor will automatically format things, which can mess-up a clean PR.

* no-need to commit new builds, or increment version numbers. Let maintainers do that.

* it may take some time before your change enters a new release. Don't sweat.
---

<h3>🕐 Staying up-to-date:</h3>
<p>your fork will become stale, when the main codebase changes</p>
<ul>
  <div>you may see this:</div>
  <img width="228" alt="image" src="https://user-images.githubusercontent.com/399657/53647381-6a76fb00-3c0b-11e9-886d-bfa0ce2070bf.png">
</ul>

<p>you have to do this yourself. It's not totally straightforward.<br/>
Everyone forgets to do this.</p>

you can do this through the <a href="https://github.com/KirstieJane/STEMMRoleModels/wiki/Syncing-your-fork-to-the-original-repository-via-the-browser">compare</a> button on github, though personally I've found this a bit confusing.

<p>I prefer to do <a href="https://gist.github.com/CristinaSolana/1885435">this stuff</a>, from Cristina Solana:</p>

```bash
git remote add upstream git://github.com/REPO_ORG/REPO_NAME.git
git fetch upstream
git pull upstream master
git push
```
then you'll see this:
<ul>
  <img width="337" alt="image" src="https://user-images.githubusercontent.com/399657/53648478-01dd4d80-3c0e-11e9-9d40-8e424001e35a.png">
</ul>

I put <a href="https://gist.github.com/spencermountain/5c3852a695cba86d8a6aabf55aff8b82">this as a bash-alias</a>, so I don't have to think about it anymore.

This ensures your next PR won't have any gross merge conflicts.

<h4>Good work! 🏆</h4>
After a few times, this stuff gets easier, I promise.

It used to be <i>so much harder</i>.

<b>git</b>, <b>github</b>, <b>homebrew</b>, and <b>nodejs</b> have really lowered the barrier to software projects. A lot of tools, and help are available