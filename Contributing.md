My background is wikipedia, I really support flexible collaboration between strangers.

I aim to be the **most-welcoming, and least-pedantic** maintainer I can be. Software is daunting enough.

Contributing to a project on github should be a `light, easy, non-scary` thing to do.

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
      <i>get the link from this button:</i>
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
      <p>this will say a bunch of stuff and download the random things your computer needs to run</p>
      <p>(you'll need <b>npm</b> installed - but that's <a href="https://www.npmjs.com/get-npm">easy</a>)</p>
      <p>this actually works pretty well usually</p>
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
<p>you can change things, and run it again. </p>
<p>try <code>npm run start</code> or <code>npm run watch</code>.</p>
<ul>(People tuck these commands inside of the <code>./package.json</code> file.)</ul>
<table>
  <tr>
    <td>
      <img src="https://user-images.githubusercontent.com/399657/53587944-afdaf000-3b59-11e9-827e-2d882f7522e8.png"/>
    </td>
    <td>
      <p><code>git status</code> shows you the changes you've made, from the official version.</p>
      <p><code>git diff</code> shows this in more detail</p>
    </td>
  </tr>
</table>

<h3> 6) Commit your changes:</h3>
put your changes into your codebase, with a <b>commit</b>. (not as scary as it sounds)
<table>
  <tr>
    <td>
      <img src="https://user-images.githubusercontent.com/399657/53588412-e9602b00-3b5a-11e9-9019-a5e389c3eab4.png"/>
    </td>
    <td>
      <p><b>git add</b> any new or modified files</p>
      
      <p><b>git commit</b> and add a small message</p>

      <p><b>git push<b> to upload it to github</p>
    </td>
  </tr>
</table>
<p>try not to add things you didn't mean to here. It's a pain to un-commit things.</p>

<p>ensure the tests are still passing, after your changes</p>
<ul><b>Bonus points</b> for adding more tests, for the new stuff you're adding!</ul>

<h3> 7) Make a pull request:</h3>
kindly offer to put your changes back into the main codebase
<table>
  <tr>
    <td>
      <img src="https://user-images.githubusercontent.com/399657/53588778-c2562900-3b5b-11e9-849c-db2e861e1d7e.png"/>
    </td>
    <td>
      <p>github does a pretty-good job at this.</p>
      <p>say hello, and explain your changes a little bit.</p>
      <p>sometimes there are concerns, or discussions to have.</p>
      <p>some maintainers ignore good Pull Requests, which is rude. It sometimes happens.</p>
    </td>
  </tr>
</table>
<p>sometimes projects have automatic tests or machine-analysis that runs during a pull request.</p>
don't let that bother you.

<p>if the maintainer asks for a change, you can just do another commit+push, and it appears automatically.</p>

<p>If the Pull Request is merged, it may take some time before your change enters a release. That's up to the maintainers, how to manage that process.</p>

Good work! 🏆
