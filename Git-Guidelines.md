Two main branches.
* `development`
* `production`

Everything else is an issue-branch.

On merges to production, `cargo test` **must pass** and it will create a release.

## Updating Issue Branches from Development Branch

To ensure transparency and collaboration, follow these steps to update your `issue` branch with the latest code from `dev`:

1. **Create a Pull Request (PR):**
   - In your GitHub repository, navigate to the `dev` branch.
   - Click on "New pull request."
   - Select `dev` as the base branch and your `issue` branch as the compare branch.
   - Provide a descriptive title and detailed description of the changes.

2. **Discuss and Review:**
   - Use the PR to discuss changes with team members.
   - Ensure all feedback and concerns are addressed.

3. **Run CI Tests:**
   - If you have Continuous Integration (CI) set up, ensure that all tests pass before merging.
   - Address any issues that arise from the CI pipeline.

4. **Merge the PR:**
   - Once the PR is approved and all checks pass, merge the PR into your `issue` branch.

5. **Update Documentation:**
   - Document any changes or new features added in the PR.
   - Update relevant sections of your project documentation.

6. **Make up make up never do it again!**

By following these steps, we maintain a clear record of changes and foster a collaborative environment.
