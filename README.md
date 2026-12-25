# Job search and resume skill for Claude

A free Claude skill that finds jobs that fit your resume, checks whether a posting is still open, and tailors your resume to a job without making anything up.

You use it by talking to Claude. There is nothing to run.

## What you can ask

- "Here's my resume. Find me jobs in Chicago or remote that I could really get."
- "Is this job still open, or has it been sitting there for months?" (paste the link)
- "Tailor my resume to this job." (paste both)
- "Find remote product manager jobs from this week that publish the pay."

## What you get

**A short list, not a feed.** Claude searches a few versions of your job title, opens the best postings, and compares what they ask for with your resume. You see up to five jobs, with what fits, what's missing, the pay if it's published, and how old the posting is.

**A straight answer on stale postings.** You see when a job was first seen and how often it was reposted.

**A resume you can defend.** Claude keeps your numbers, titles and dates as they are, shows each rewritten line beside the original, and lists what the job wants that your resume doesn't show.

## Install

### Claude app (web, desktop or phone)

1. Download `job-search-and-resume.zip` from [Releases](https://github.com/jobshifu/job-search-resume-skill/releases).
2. On the web or desktop, open **Plugins**, press **Add**, choose **Upload plugin** and pick the file. If your sidebar says **Customize** instead, go to **Customize**, then **Skills**, press **+** and upload it there.
3. Add live job search: open **Settings**, then **Connectors**, then **Browse connectors**, and search for JobShifu.

Skills work on every Claude plan, including Free. They need **Code execution and file creation** turned on in Claude's settings.

### Claude Code

```
/plugin marketplace add jobshifu/job-search-resume-skill
/plugin install job-search-and-resume@jobshifu
```

To turn on job search, type `/mcp`, choose **jobshifu** and sign in with a free JobShifu account.

To search without an account, add the no-sign-in address instead:

```
claude mcp add --transport http jobshifu-public https://mcp.jobshifu.com/public
```

## Where the jobs come from

Job search runs on [JobShifu](https://jobshifu.com/?utm_source=github&utm_medium=skill&utm_campaign=job-search-skill), which reads jobs from employers' own career sites. It covers the United States, Canada, the United Kingdom, Ireland, Australia, New Zealand and India, plus remote roles.

With a free account, Claude can search, open postings, list your saved jobs and set up job alerts, and show how well each job fits you if you turn that on. Without an account you get the first page of each search and full postings.

The resume part works without JobShifu.

## What it won't do

- Apply to jobs or message anyone for you.
- Add a skill, number or job title you didn't give it.

Claude can still make mistakes. Read the "What changed" list before you send a resume.

## Your data

Your resume stays in your Claude chat, under your Claude plan's terms. When Claude searches or checks a posting, it calls JobShifu at `mcp.jobshifu.com`. JobShifu receives the search words, place and filters, or the posting link, not your resume. It keeps a log of search words, places and filters for up to 180 days, with nothing that says who searched, plus usage counts.

When you sign in, Claude can read your saved jobs, and JobShifu keeps a daily record in your account of how many searches you made and the last one you typed. You can disconnect Claude or delete your data in JobShifu's Settings. The [privacy policy](https://jobshifu.com/privacy) has the details.

## Who makes this

[JobShifu](https://jobshifu.com/?utm_source=github&utm_medium=skill&utm_campaign=job-search-skill), an AI job search agent. Problems or ideas: open an issue or write to [support@jobshifu.com](mailto:support@jobshifu.com).

MIT license. Copy it, change it, share it.
