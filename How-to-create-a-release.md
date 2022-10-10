# Pre-Release
- Make all necessary modification via a Pull request
- **Ensure to change the [emasser version](https://github.com/mitre/emasser/blob/main/lib/emasser/version.rb)**
- Merge the pull request into the main branch
- A `Draft` release is generated with then next release number

**NOTE:** ***If the [emasser version](https://github.com/mitre/emasser/blob/main/lib/emasser/version.rb) number is not changed, the RubyGem will not be published to the GitHub Package Registry (GPR) or to the RubyGems registry due to duplicate version not being allowed.***

# Release
* Go to the [Releases page](https://github.com/mitre/emasser/releases) 
* Click on the newly created `Draft` release button (the release numeric value)
    ![image](https://user-images.githubusercontent.com/13986875/194678511-c92cf211-1054-4810-b5ba-9b6cb8095db1.png)
* On the release pages click the edit button
    ![image](https://user-images.githubusercontent.com/13986875/194678587-d5546788-d953-4408-b730-4133fc24f4f3.png)
* Ensure that the tile matches the tag version number
* Make any necessary comments on the blocks provided `Changes` or `Features`
* Click the `Publish release` button

  ![image](https://user-images.githubusercontent.com/13986875/194678852-d681412e-0328-46b0-b82b-308633c6fd8f.png)

# Post-Release
* Verify that the following emasser package was generated and release to the appropriate registries:
  * [RubyGems](https://rubygems.org/gems/emasser)
  * [DockeHub](https://hub.docker.com/r/mitre/emasser/tags)
* Verify that the [latest release version](https://github.com/mitre/emasser/releases) is the one just created 