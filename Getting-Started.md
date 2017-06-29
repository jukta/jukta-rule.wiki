# Single rule
`DateFormat df = new SimpleDateFormat("dd.MM.yy hh:mm:ss");

        DefaultRuleSet<InputModel, String> ruleSet = RuleSetBuilder
                .singleRuleSet("test", InputModel.class, String.class)
                .addField("f1", new JuelValueExtractor<>("${in.field1}", String.class), 0)
                .addField("f2", new JuelValueExtractor<>("${in.field2}", String.class), 1)
                .addField("f3", new JuelValueExtractor<>("${in.date}", Date.class), 1).build();

        StringPredicateBuilder stringPredicateBuilder = StringPredicateBuilder.builder();
        DatePredicateBuilder datePredicateBuilder = DatePredicateBuilder.builder(df);

        RuleBuilder.rule("Rule 1", ruleSet)
                .addPredicate("f1", stringPredicateBuilder.predicate("*"))
                .addPredicate("f2", stringPredicateBuilder.predicate("*"))
                .addPredicate("f3", datePredicateBuilder.predicate("01.01.2016 01:01:01"))
                .setResultFactory(new SimpleJuelResultFactory<>("result 1 ${in.field1}", InputModel.class, String.class))
                .build(ruleSet);

        RuleBuilder.rule("Rule 2", ruleSet)
                .addPredicate("f1", stringPredicateBuilder.predicate("*"))
                .addPredicate("f2", stringPredicateBuilder.predicate("value2"))
                .addPredicate("f3", datePredicateBuilder.predicate("< 01.01.2016 01:01:02"))
                .setResultFactory(new SimpleJuelResultFactory<>("result 2 ${in.field2}", InputModel.class, String.class))
                .build(ruleSet);

        System.out.println(ruleSet.eval(new InputModel("value0", "value2", df.parse("01.01.2016 01:01:01"))));`