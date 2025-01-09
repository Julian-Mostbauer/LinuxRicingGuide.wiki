# How to collaborate
This tutorial will be requiring an already cloned copy of this repository and the basic git setup.
It will also be requiring you to be checked out into your Dev branch e.g. `dev-erik` in my case.

## Syncing your branch
The first step for pushing some commits is to get your Dev branch up to date.
For this, navigate to GitHub and switch the view to your branch.
![image](https://github.com/user-attachments/assets/5245fec8-d637-4b94-85b4-48463ea68a50)

Next up, check if your branch is up to date.
If this message notifies you that your branch is `n commits behind master`, your branch is not up to date.
This means we need to sync it. If it does not show this message, or it only says `n commits ahead of master` you are good to go and can proceed to the next step, **Updating your local repository**.

![image](https://github.com/user-attachments/assets/9122e43b-631d-45b2-b1df-0a727a2d243a)
![image](https://github.com/user-attachments/assets/c48d2e74-c271-4573-8125-b54750acf4c6)

### Creating a Sync pull request (only if not up to date)
Creating a sync pull request can once again be done trough GitHub.
For this, click the message saying you are behind master.
After this, you will end up in the following menu.

![image](https://github.com/user-attachments/assets/238d2677-f669-48d2-86a3-94559595a8ee)

Make sure the **base (left)** is set to your branch and the **compare (right)** is set to master.
After that, click the **Create pull request** button.
Now, you are in the main pull request menu.

Firstly, optionally set the title to "Sync" and optionally clear the content text box.

![image](https://github.com/user-attachments/assets/c01dc9ba-9c49-4bfe-981d-81e0906eccc2)

After all checks have been completed, you can proceed to merge your pull request by clicking the **Merge** and then **Confirm Merge** buttons.

![image](https://github.com/user-attachments/assets/1e85ce4e-aca5-4ddf-a86a-6527a268e444)
![image](https://github.com/user-attachments/assets/7951b378-6c94-4970-b4d3-e95847e32853)

## Updating your local repository
This can be done trough various means.
The most common and versatile way you can do this is by running `git push` in the command line.
Since most of our collaborators are working in WebStorm, i will cover this way too.

In the git tool windows, click **Update Project**

![image](https://github.com/user-attachments/assets/c67df6db-a6f7-4269-8f25-10a108534999)

Then, click **OK**.

![image](https://github.com/user-attachments/assets/8dba5136-2039-413f-a9be-ffa66fd065f9)

Congrats, you have now updated your local repository.
It is required that you do this every time you want to push some commits.

## Pushing your commits
This is the most basic step of the operation.
I will not go into detail here since this is very easy to learn via google.

## Syncing your commits from your Dev branch to the `master` branch
This step will be done again, via a pull request.

For this, navigate to the GitHub page and switch the view to your repository as mentioned before.
Your message should now be looking like this.

![image](https://github.com/user-attachments/assets/9122e43b-631d-45b2-b1df-0a727a2d243a)

If it still says, `n commits behind master`, you need to sync your branch and update your local repository. This rarely happens though since if you follow the tutorial you will have done this ahead of time.

Make sure the **base (left)** is set to master and the **compare (right)** is set to your dev branch.
Then, proceed with creating the pull request.

![image](https://github.com/user-attachments/assets/450e0317-0677-4ac0-b889-587436b776b0)

Next up, find a good title, a fitting description and request a review.
Finally, click **Create Pull Request**.

![image](https://github.com/user-attachments/assets/29affcdf-a879-4ec7-becd-a977d13f4930)

You **DO NOT** need to merge this request yourself, since it requires a review and you already requested one.
The following image shows the state before review.

![image](https://github.com/user-attachments/assets/088f2735-a85b-4e30-852b-1911fd148883)

After Merging your PR should look like this. **NEVER DELETE YOUR BRANCH**

![image](https://github.com/user-attachments/assets/09c56217-cdbc-47e0-b991-94cce0614b8c)

After this, you have successfully updated the repo with your new content.
