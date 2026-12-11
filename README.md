# Grade QC

Grade QC compares Blackboard letter grades with the instructor gradebook. It is a static web app. All parsing, matching, and grade calculations run in browser memory. The page has no external dependencies, network requests from its code, analytics, or persistent data storage. Only the app files belong in this repository.

## Run a comparison

1. Open `index.html` in a browser, or open the published GitHub Pages URL.
2. On the Blackboard side, paste an Excel range containing **Last Name**, **First Name**, and the letter grade column. For a progress grade, choose **PROG Grade**. With nonadjacent columns, choose **Separate columns** and paste the same rows into each box without headers.
3. On the instructor side, choose the name format and paste the name and grade columns. The default accepts names such as `Jordan Lee`, `Jordan M. Lee Jr.`, and `Lee,Jordan Morgan`. For progress grades, select **Name** and **Prog %**. Check the column mappings for both sources.
4. Paste the course's cutoffs, one letter and inclusive minimum percentage per line. A value such as `90` or `90%` means 90 percent. When standard letter grades share a cutoff, the higher letter grade takes precedence. Enter `F NA` to award F below the lowest numeric cutoff. If the instructor grades are already letters, the cutoffs can be blank. For numeric values without a percent sign, choose the scoring scale. The checker uses the precision you paste, so copy more decimal places if your course uses unrounded scores.
5. Select **Compare grades**. A first and last name must identify a unique row in both sheets for an automatic comparison. Middle names and suffixes are optional for matching. The default view shows grade differences, missing rows, incomplete names and uncertain matches. Confirm a suggested or other unpaired row to check its letter grade. Row numbers refer to lines in each paste, including the header if provided. **Clear all** removes inputs and results from this page.

The **Load fictional example** button provides test inputs with illustrative cutoffs.

## PROG and final comment cards

Paste your section’s PROG or final letter grades in the Blackboard input. The selected column can have any header. Check the grade column mapping, then select **Build comment-card worklist**. This works with either Blackboard paste method and requires only the Blackboard data. The list groups deficient grades (C− or below) and incompletes (I, IC, IU). Both groups need comments at PROG. At finals, IU cards are optional. Incomplete or duplicate names and unrecognized or blank grades appear for review. Source row numbers refer to the pasted Blackboard data. The worklist covers grade-based cards. Submit cards in COMPASS. Changing the Blackboard input or choosing **Clear all** clears the worklist.

## GitHub Pages

In the repository, go to **Settings → Pages**, set **Source** to **Deploy from a branch**, then choose **main** and **/ (root)** and save. Availability for a private repository depends on the organization’s plan and settings. The application also runs directly from the downloaded HTML file without internet access.
