# DomainCanary for Claude

Check a domain's SPF, DKIM and DMARC records from Claude, build an SPF record, find out what a
bounce means, and read a DMARC aggregate report. This plugin connects Claude to the server that
[DomainCanary](https://domaincanary.com) runs at `https://domaincanary.com/mcp`. It also adds a
skill with instructions that Claude follows to pick the right tool for each question. You don't
need an account, and there's no key or token in the plugin.

## Install

In Claude Code, add this repository as a marketplace, then install the plugin:

```sh
claude plugin marketplace add domaincanary/domaincanary-plugin
claude plugin install domaincanary@domaincanary
```

Then ask something like "check the email authentication on example.com".

## What it does

- `check_domain`: ask for a check on a domain and you get its live DMARC, SPF and DKIM records, what's wrong with each, and the exact records to publish.
- `build_spf`: list the services that send your mail and you get one SPF record for all of them, and how many of the ten allowed DNS lookups it uses.
- `explain_bounce`: paste a bounce or an SMTP error and you get what the receiving server refused, what to change and when the bounces stop.
- `analyze_report`: paste the XML of a DMARC aggregate report and you see which senders passed and which failed.

None of them changes your DNS. You publish the records yourself at your DNS host.

## What it sends to domaincanary.com

Every call goes to `https://domaincanary.com/mcp`, and nowhere else. Each tool sends only what
its check needs:

- `check_domain`: the domain name, and the DKIM selector if you gave one.
- `build_spf`: the names of your sending services, and the domain and IP addresses if you gave them.
- `explain_bounce`: the bounce text you pasted.
- `analyze_report`: the report XML you pasted.

For a domain check or an SPF record, the server looks up the domain's records in public DNS.
We don't write anything you send to a database, to disk or to a log. You can read the full
details in the [privacy policy](https://domaincanary.com/privacy#the-connector-for-chatgpt-codex-and-claude).

## Help

The guide at https://domaincanary.com/guides/check-your-domain-from-chatgpt-or-claude shows the
tools at work. Questions go to contact@domaincanary.com.

## Licence

MIT. See [LICENSE](LICENSE).
