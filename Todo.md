## Add terminationGracePeriodSeconds to consul

Add `terminationGracePeriodSeconds` c.f.
https://github.com/GarnerCorp/loki/blob/master/charts/standalone-loki/templates/statefulset.yaml#L99
To
https://github.com/GarnerCorp/loki/blob/master/charts/modular-loki/templates/consul/consul-dpl.yaml

Ref https://github.com/hashicorp/consul/issues/10971