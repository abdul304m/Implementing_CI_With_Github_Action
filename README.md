# Implementing_CI_With_Github_Action 

## Step 1 — Confirm your project files
- Make sure your repo has:

- package.json

- package-lock.json (so caching works reliably with npm).
![package-json](./New-Pic-32/1.Package-json.png)

![install](./New-Pic-32/2.Install-express.png).

![install](./New-Pic-32/3.install-jest.png).

![for-installing-multiple-package](./New-Pic-32/4.for-install-multiple.png).

## Step 2 — Create the workflow file
- Create a folder and file: " .github/workflows/ci.yml". 

## Step 3 — Add the workflow name and triggers
- This runs on pushes and PRs to main:

![Add-workflow](./New-Pic-32/5.Add-workflow.png).

## Step 4 — Define a job and the runner
- We’ll run on Ubuntu for now:

![Define-Job](./New-Pic-32/6.Define-a-job.png).

## Step 5 — Add a matrix of Node versions
- This is what makes the job run in parallel (once per version):
![Add-matrix](./New-Pic-32/7.Add-matrix.png).

Note: 12 & 14 are EOL; keep them if you’re verifying legacy support. Otherwise switch to [16.x, 18.x, 20.x].

## Step 6 — Add the build steps (checkout → setup node → cache → install → test).

![Add-build-steps](./New-Pic-32/8.Add-build-steps.png).


## Step 8 — Commit and push
- Commit the file and push to your repo’s main (or open a PR).
- GitHub → Actions tab → you’ll see 3 parallel jobs (one per Node version).

![Github-Action](./New-Pic-32/9.Github-Action.png).

#  Lesson 3: Integrating Code Quality Checks
 Objectives:
- Integrate code analysis tools into the GitHub Actions workflow.

- Configure linters and static code analyzers for maintaining code quality.

## 1. Install ESLint in your project
- In your project folder, run:
" npm install --save-dev eslint" 
![eslint](./New-Pic-32/10.eslint.png).

This makes sure ESLint is available both locally and in GitHub Actions.

## 2. Create an ESLint config file
- Create a file called .eslintrc.json in the root of your repo:

![eslint-file](./New-Pic-32/11.eslint-file.png)

This says:
- Use modern JavaScript rules.
- Enable Node.js environment.

- Start with ESLint’s recommended rules.

- Warn if a variable is unused, but allow console.log.

## 3. Update your GitHub Actions workflow
- Open your .github/workflows/ci.yml and add a lint step after npm ci but before tests:

Now, every time you push code or open a pull request, GitHub Actions will:

Install dependencies

Run tests

Run ESLint (fail the build if lint errors are found)


Since you’ve added ESLint to your workflow, the next step is to test it in CI:

Make a small change in your repo (so GitHub Actions runs again). For example: "echo "console.log('CI Lint Test');" >> index.js"

## Commit and push:

git add index.js
git commit -m "Add lint test log"
git push

![commit](./New-Pic-32/12.commit.png)

Go to your repo → Actions tab → watch the workflow run.

It should now run tests and then ESLint .

If there’s a lint error, it will fail, otherwise it will pass.

![Lint-test](./New-Pic-32/13.lint-test.png)
