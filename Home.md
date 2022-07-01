Welcome to the amateur contesting standard wiki!

This Wiki is currently editable by anyone with a GitHub account and is intended to shape the discussion surrounding the introduction of an Amateur Radio shared open contesting standard that can serve contest organisers, contest software developers and contest participants.


# Audience

The users of this standard are represented across the amateur radio community in many different roles. It's intended that a contest definition can be utilised by all of the following:

* Organisers - people who validate the rules, manage, coordinate, publicise and promote an amateur contest.
* Participants - amateurs who use the rules to operate their amateur station to make contacts in a contest.
* Software - tools that use the rules to assist with creating valid logs ready for submission.
* Scoring - tools that use the rules to process submitted logs to create a valid score.


# Rationale

Amateur Radio Contesting is an activity enjoyed by many members of the amateur community.

In a typical contest an organiser conceives of a contest, devises a set of rules, writes them down in human readable form and publishes them as a document or website (or both).

The application developer for contesting software reads those rules and interprets them to implement a programmatic version within their software. Once the software is updated, the developer publishes their application.

A contester downloads the latest version of a contesting application and participates in the contest, using the combination of the human readable rules and the software implemented interpretation of the rules, to make contacts. After completion, the contester submits their log to the organiser.

The organiser processes the log to arrive at an official score. The scoring is either handled manually, by interpreting the human rules, or processed by software, using an implementation of the rules, which is arrived at separately from the software defined by the contesting application developer.

This means that there are at least two software versions of the rules, but in reality there are many more, each derived from a different application by a different developer who supports a particular contest.

None of these interpretations are validated by the organiser and there is no mechanism to update the rules without involving the software developers of both the contesting application(s), or the scoring application.

Abortive and incomplete attempts at streamlining this process exist in the popular ``N1MM`` and ``tlf`` contesting tools which support a limited form of user defined contests, but even ``N1MM`` includes this disclaimer in their documentation:

> While UDC files give a user extensive options for adapting N1MM Logger+ to the rules of many contests, they cannot provide the same control that a programmer has, or that may be required to fully implement them. For example, a contest defined with a UDC file can only give a fixed number of points per QSO. Many contests (WPX is a good example) are more complicated. Also, in many contests the rules are different for contestants from one area than for those from another – a good example is QSO parties with different rules for in-state and out of state participants. In those cases, it may make sense to create two UDC contests, for use by in-area and out-of-area contestants. 

The aim of the standard being developed here is to overcome these limitations by making the standard include the same control that a programmer has.

In using an open shared standard, user defined contest files could become universal, shared and documented for the entire community.


# Methods

Contest definitions currently either exist in human readable (and not computer readable) form. Limited attempts have been made to create keywords to manage the infinite variety of contest rules, but this results in a perpetually incomplete list. Instead this aims to develop a set of requirements for scoring and ruling of a contest.


## Example: contest_time

The time when a contest runs is part of every contest rule set. Software uses this to determine if logging can start, or when checking scores, if a log entry is valid from a time perspective. A contester requires the time to know when to fire up their radio to get on air and make noise.

```
function contest_time () {
	return {
		'start': "2022-10-29T00:00:00.000Z",
		'finish': "2022-10-30T00:00:00.000Z"
	}
}
```

Implemented as a (for example) JavaScript function, all software could use the same method to derive the contesting times.

## Example: valid_contest_band

Every contest defines which bands are permitted and which ones are not. Contesting software needs to alert the contester that they're operating on an incorrect band and scoring software needs to process log entries that are on an invalid band.

```
function valid_contest_band (currentBand) {
	const contestBand = new Set();

	// List of the bands that are permitted in this contest
	contestBand.add(1.8);
	contestBand.add(3.5);
	contestBand.add(7);
	contestBand.add(14);
	contestBand.add(21);
	contestBand.add(28);
	
	// Return True if the current band is valid
	return contestBand.has(currentBand);
}
```

# How to develop this?

From a contest rules perspective, there are inputs and outputs.

## Inputs

What are the elements available to a particular environment? A radio has a current frequency and current mode. A user can enter any number of details in an exchange and a log can contain a specific set of fields.

All these are examples of inputs.

## Outputs

An output might be a timestamp, or a validation check, or a calculated score.


# Contributors:
* Onno VK6FLAB