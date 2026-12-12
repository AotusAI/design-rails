---
name: Ruby on Rails design rules
description: Ruby on Rails design edit rules. Use when editing Ruby on Rails source from Design Mode or for design changes in that stack.
trigger: manual
---
# Ruby on Rails: Design Mode edit rules

Rails. Turn on view annotations for the session (config.action_view.annotate_rendered_view_with_filenames = true in config/environments/development.rb). Change classes in ERB (keep <%= %> and helpers like class: in tag helpers intact). Text goes through t(".key") when the view already does (edit config/locales).
