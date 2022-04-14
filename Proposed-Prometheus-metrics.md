```
# HELP submissions Number of submissions per contest per judgement type
# TYPE submissions gauge
submissions{contest="nwerc18",judgement="AC"} 5
# HELP submissions_queued Number of queued submissions
# TYPE submissions_queued gauge
submissions_queued{contest="nwerc18"} 1
# HELP teams_with_queued_submission Number of teams that have a queued submission
# TYPE teams_with_queued_submission gauge
teams_with_queued_submission{contest="nwerc18"} 1
# HELP teams_total Total number of teams
# TYPE teams_total gauge
teams_total{contest="nwerc18"} 150
# HELP teams_with_correct_submission Number of teams that have solved at least one problem
# TYPE teams_with_correct_submission gauge
teams_with_correct_submission{contest="nwerc18"} 137
# HELP teams_with_submission Number of teams that have submitted at least once
# TYPE teams_with_submission gauge
teams_with_submission{contest="nwerc18"} 138
# HELP submissions_per_problem Submissions per problem and per judgement type
# TYPE submissions_per_problem gauge
submissions_per_problem_total{contest="nwerc18",problem="A",judgement="AC"} 3
# HELP team_rank Rank per team
# TYPE team_rank gauge
team_rank{contest="nwerc18",team="3"} 1
# HELP clarifications_total Number of clarifications
# TYPE clarifications_total gauge
clarifications_total{contest="nwerc18"} 10
# HELP clarifications_replied Number of replied clarifications
# TYPE clarifications_replied gauge
clarifications_replied{contest="nwerc18"} 5
```