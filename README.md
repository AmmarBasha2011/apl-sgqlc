# مكتبة sgqlc للغة APL

مكتبة sgqlc للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `sgqlc`.

## التثبيت

```
عمار مكتبة تحميل sgqlc
```

أو من داخل مشروعك:

```apl
استورد sgqlc
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `sgqlc`، فلازم تكون متسطبة:

```
pip install sgqlc
```

## الكلمات اللي بتضيفها

**235 عنصراً عربياً** (الدوال: 234، الثوابت: 1).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `سجقلك_أنواع_ID` | `sgqlc.types.ID` | دالة |
| `سجقلك_أنواع_O_قاموس` | `sgqlc.types.ODict` | دالة |
| `سجقلك_أنواع_أساس_عنصر` | `sgqlc.types.BaseItem` | دالة |
| `سجقلك_أنواع_أساس_ميتا` | `sgqlc.types.BaseMeta` | دالة |
| `سجقلك_أنواع_أساس_ميتا_ويث_تيبينام` | `sgqlc.types.BaseMetaWithTypename` | دالة |
| `سجقلك_أنواع_أساس_نوع` | `sgqlc.types.BaseType` | دالة |
| `سجقلك_أنواع_أساس_نوع_ويث_تيبينام` | `sgqlc.types.BaseTypeWithTypename` | دالة |
| `سجقلك_أنواع_إنشاء_ريليز_نوع` | `sgqlc.types.create_realize_type` | دالة |
| `سجقلك_أنواع_اتحاد` | `sgqlc.types.Union` | دالة |
| `سجقلك_أنواع_اتحاد_ميتا` | `sgqlc.types.UnionMeta` | دالة |
| `سجقلك_أنواع_ارج` | `sgqlc.types.Arg` | دالة |
| `سجقلك_أنواع_ارج_قاموس` | `sgqlc.types.ArgDict` | دالة |
| `سجقلك_أنواع_بولين` | `sgqlc.types.Boolean` | دالة |
| `سجقلك_أنواع_تاريخ_ووقت_تاريخ` | `sgqlc.types.datetime.Date` | دالة |
| `سجقلك_أنواع_تاريخ_ووقت_تاريخ_كونفيرتير` | `sgqlc.types.datetime.Date.converter` | دالة |
| `سجقلك_أنواع_تاريخ_ووقت_تاريخ_ووقت` | `sgqlc.types.datetime.DateTime` | دالة |
| `سجقلك_أنواع_تاريخ_ووقت_تاريخ_ووقت_كونفيرتير` | `sgqlc.types.datetime.DateTime.converter` | دالة |
| `سجقلك_أنواع_تاريخ_ووقت_وقت` | `sgqlc.types.datetime.Time` | دالة |
| `سجقلك_أنواع_تاريخ_ووقت_وقت_كونفيرتير` | `sgqlc.types.datetime.Time.converter` | دالة |
| `سجقلك_أنواع_جلب_فاريابل_ور_لاشيء` | `sgqlc.types.get_variable_or_none` | دالة |
| `سجقلك_أنواع_جلب_فاريابل_ور_لاشيء_ينبوت` | `sgqlc.types.get_variable_or_none_input` | دالة |
| `سجقلك_أنواع_جلب_قائمة_جسون` | `sgqlc.types.get_list_json` | دالة |
| `سجقلك_أنواع_جلب_قائمة_ينبوت` | `sgqlc.types.get_list_input` | دالة |
| `سجقلك_أنواع_ريلي_باج_معلومات` | `sgqlc.types.relay.PageInfo` | دالة |
| `سجقلك_أنواع_ريلي_كونيكتيون` | `sgqlc.types.relay.Connection` | دالة |
| `سجقلك_أنواع_ريلي_كونيكتيون_ارجس` | `sgqlc.types.relay.connection_args` | دالة |
| `سجقلك_أنواع_ريلي_نود` | `sgqlc.types.relay.Node` | دالة |
| `سجقلك_أنواع_ستشيما` | `sgqlc.types.Schema` | دالة |
| `سجقلك_أنواع_سكالار` | `sgqlc.types.Scalar` | دالة |
| `سجقلك_أنواع_سكالار_كونفيرتير` | `sgqlc.types.Scalar.converter` | دالة |
| `سجقلك_أنواع_صحيح` | `sgqlc.types.Int` | دالة |
| `سجقلك_أنواع_عشري` | `sgqlc.types.Float` | دالة |
| `سجقلك_أنواع_فاريابل` | `sgqlc.types.Variable` | دالة |
| `سجقلك_أنواع_فيلد` | `sgqlc.types.Field` | دالة |
| `سجقلك_أنواع_قائمة_من` | `sgqlc.types.list_of` | دالة |
| `سجقلك_أنواع_كسول` | `sgqlc.types.Lazy` | دالة |
| `سجقلك_أنواع_كسول_ريسولف` | `sgqlc.types.Lazy.resolve` | دالة |
| `سجقلك_أنواع_كونتينير_نوع` | `sgqlc.types.ContainerType` | دالة |
| `سجقلك_أنواع_كونتينير_نوع_ميتا` | `sgqlc.types.ContainerTypeMeta` | دالة |
| `سجقلك_أنواع_نص` | `sgqlc.types.String` | دالة |
| `سجقلك_أنواع_نوع` | `sgqlc.types.Type` | دالة |
| `سجقلك_أنواع_نون_نول` | `sgqlc.types.non_null` | دالة |
| `سجقلك_أنواع_ونكنون_نوع` | `sgqlc.types.UnknownType` | دالة |
| `سجقلك_أنواع_ويد_UUID` | `sgqlc.types.uuid.UUID` | دالة |
| `سجقلك_أنواع_ويد_UUID_كونفيرتير` | `sgqlc.types.uuid.UUID.converter` | دالة |
| `سجقلك_أنواع_ينبوت` | `sgqlc.types.Input` | دالة |
| `سجقلك_أنواع_ينتيرفاك` | `sgqlc.types.Interface` | دالة |
| `سجقلك_أنواع_ينوم` | `sgqlc.types.Enum` | دالة |
| `سجقلك_أنواع_ينوم_ميتا` | `sgqlc.types.EnumMeta` | دالة |
| `سجقلك_كوديجين_جلب_ارج_بارس` | `sgqlc.codegen.get_arg_parse` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور` | `sgqlc.codegen.schema.JSONOutputVisitor` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_بولين_قيمة` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_BooleanValue` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_بولين_قيمة_2` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_boolean_value` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_صحيح_قيمة` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_IntValue` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_صحيح_قيمة_2` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_int_value` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_عشري_قيمة` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_FloatValue` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_عشري_قيمة_2` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_float_value` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_قائمة_قيمة` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_ListValue` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_قائمة_قيمة_2` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_list_value` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_نص_قيمة` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_StringValue` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_نص_قيمة_2` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_string_value` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_نول_قيمة` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_NullValue` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_نول_قيمة_2` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_null_value` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_وبجيكت_فيلد` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_ObjectField` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_وبجيكت_فيلد_2` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_object_field` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_وبجيكت_قيمة` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_ObjectValue` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_وبجيكت_قيمة_2` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_object_value` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_ينوم_قيمة` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_EnumValue` | دالة |
| `سجقلك_كوديجين_ستشيما_JSON_اوتبوت_فيسيتور_ليف_ينوم_قيمة_2` | `sgqlc.codegen.schema.JSONOutputVisitor.leave_enum_value` | دالة |
| `سجقلك_كوديجين_ستشيما_أضف_ارجومينتس` | `sgqlc.codegen.schema.add_arguments` | دالة |
| `سجقلك_كوديجين_ستشيما_إلى_دوكسترينج` | `sgqlc.codegen.schema.to_docstring` | دالة |
| `سجقلك_كوديجين_ستشيما_بارس_جرافقل_قيمة_إلى_جسون` | `sgqlc.codegen.schema.parse_graphql_value_to_json` | دالة |
| `سجقلك_كوديجين_ستشيما_بارس_سكالار_يمبورت` | `sgqlc.codegen.schema.parse_scalar_import` | دالة |
| `سجقلك_كوديجين_ستشيما_جرافقل_نوع_إلى_نص` | `sgqlc.codegen.schema.graphql_type_to_str` | دالة |
| `سجقلك_كوديجين_ستشيما_جلب_باسينام_نويكست` | `sgqlc.codegen.schema.get_basename_noext` | دالة |
| `سجقلك_كوديجين_ستشيما_جين_اوت_ملف` | `sgqlc.codegen.schema.gen_out_file` | دالة |
| `سجقلك_كوديجين_ستشيما_جين_ستشيما_اسم` | `sgqlc.codegen.schema.gen_schema_name` | دالة |
| `سجقلك_كوديجين_ستشيما_حمّل_ستشيما` | `sgqlc.codegen.schema.load_schema` | دالة |
| `سجقلك_كوديجين_ستشيما_خطأ_قيمة` | `sgqlc.codegen.schema.FalseValue` | دالة |
| `سجقلك_كوديجين_ستشيما_صحيح_قيمة` | `sgqlc.codegen.schema.TrueValue` | دالة |
| `سجقلك_كوديجين_ستشيما_كلينوب_ستشيما_اسم` | `sgqlc.codegen.schema.cleanup_schema_name` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين` | `sgqlc.codegen.schema.CodeGen` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب` | `sgqlc.codegen.schema.CodeGen.write` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_أنواع` | `sgqlc.codegen.schema.CodeGen.write_types` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_ارج` | `sgqlc.codegen.schema.CodeGen.write_arg` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_بانير` | `sgqlc.codegen.schema.CodeGen.write_banner` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_ريلي_فيكسوب` | `sgqlc.codegen.schema.CodeGen.write_relay_fixup` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_فيلد_اوتبوت` | `sgqlc.codegen.schema.CodeGen.write_field_output` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_فيلد_دوكسترينج` | `sgqlc.codegen.schema.CodeGen.write_field_docstring` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_فيلد_ينبوت` | `sgqlc.codegen.schema.CodeGen.write_field_input` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_نوع_اتحاد` | `sgqlc.codegen.schema.CodeGen.write_type_union` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_نوع_سكالار` | `sgqlc.codegen.schema.CodeGen.write_type_scalar` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_نوع_كونتينير` | `sgqlc.codegen.schema.CodeGen.write_type_container` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_نوع_وبجيكت` | `sgqlc.codegen.schema.CodeGen.write_type_object` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_نوع_ينبوت_وبجيكت` | `sgqlc.codegen.schema.CodeGen.write_type_input_object` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_نوع_ينتيرفاك` | `sgqlc.codegen.schema.CodeGen.write_type_interface` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_نوع_ينوم` | `sgqlc.codegen.schema.CodeGen.write_type_enum` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_هيدير` | `sgqlc.codegen.schema.CodeGen.write_header` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اكتب_ينتري_بوينتس` | `sgqlc.codegen.schema.CodeGen.write_entry_points` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_اناليز` | `sgqlc.codegen.schema.CodeGen.analyze` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_جلب_بي_فيلدس_اند_سيبلينجس` | `sgqlc.codegen.schema.CodeGen.get_py_fields_and_siblings` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_جلب_دوكسترينج` | `sgqlc.codegen.schema.CodeGen.get_docstring` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_جلب_ديبيند_رتّب_مفتاح` | `sgqlc.codegen.schema.CodeGen.get_depend_sort_key` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_جلب_مسار` | `sgqlc.codegen.schema.CodeGen.get_path` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_جلب_نوع_ريف` | `sgqlc.codegen.schema.CodeGen.get_type_ref` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_جلب_ينوم_دوكسترينج` | `sgqlc.codegen.schema.CodeGen.get_enum_docstring` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_ديبيند_كمب` | `sgqlc.codegen.schema.CodeGen.depend_cmp` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_ديبيند_كمب_كيند` | `sgqlc.codegen.schema.CodeGen.depend_cmp_kind` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_ديبيند_كمب_ينتيرفاسيس` | `sgqlc.codegen.schema.CodeGen.depend_cmp_interfaces` | دالة |
| `سجقلك_كوديجين_ستشيما_كود_جين_يملك_يفاك` | `sgqlc.codegen.schema.CodeGen.has_iface` | دالة |
| `سجقلك_كوديجين_ستشيما_مين` | `sgqlc.codegen.schema.main` | دالة |
| `سجقلك_كوديجين_ستشيما_نول` | `sgqlc.codegen.schema.Null` | دالة |
| `سجقلك_كوديجين_ستشيما_هاندل_كوماند` | `sgqlc.codegen.schema.handle_command` | دالة |
| `سجقلك_كوديجين_مين` | `sgqlc.codegen.main` | دالة |
| `سجقلك_كوديجين_وبيراتيون_أضف_ارجومينتس` | `sgqlc.codegen.operation.add_arguments` | دالة |
| `سجقلك_كوديجين_وبيراتيون_بارسيد_ستشيما_اسم` | `sgqlc.codegen.operation.ParsedSchemaName` | دالة |
| `سجقلك_كوديجين_وبيراتيون_بارسيد_ستشيما_اسم_بارس_ستشيما_اسم` | `sgqlc.codegen.operation.ParsedSchemaName.parse_schema_name` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون` | `sgqlc.codegen.operation.GraphQLToPython` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_جلب_نود_لوكاتيون` | `sgqlc.codegen.operation.GraphQLToPython.get_node_location` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ريبورت_بوسيبل_نوع_فاليداتيون` | `sgqlc.codegen.operation.GraphQLToPython.report_possible_type_validation` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ريبورت_فاريابل_ديفينيتيون` | `sgqlc.codegen.operation.GraphQLToPython.report_variable_definition` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ريبورت_فاليداتيون_خطأ` | `sgqlc.codegen.operation.GraphQLToPython.report_validation_error` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ريبورت_فيلد_ارجومينت_فاليداتيون` | `sgqlc.codegen.operation.GraphQLToPython.report_field_argument_validation` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ريبورت_نوع_فاليداتيون` | `sgqlc.codegen.operation.GraphQLToPython.report_type_validation` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ريبورت_نوع_فيلد_فاليداتيون` | `sgqlc.codegen.operation.GraphQLToPython.report_type_field_validation` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ريبورت_ونكنون_فاريابل` | `sgqlc.codegen.operation.GraphQLToPython.report_unknown_variable` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ريبورت_ونوسيد_فاريابليس` | `sgqlc.codegen.operation.GraphQLToPython.report_unused_variables` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_سيليكتيون_اسم` | `sgqlc.codegen.operation.GraphQLToPython.selection_name` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_سيليكتيون_ضبط_يملك_فراجمينتس` | `sgqlc.codegen.operation.GraphQLToPython.selection_set_has_fragments` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ضبط_فاريابل_ديفينيتيون_نوع` | `sgqlc.codegen.operation.GraphQLToPython.set_variable_definition_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_فاليدات_ريكويريد_ارجومينتس` | `sgqlc.codegen.operation.GraphQLToPython.validate_required_arguments` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_فاليدات_قيمة` | `sgqlc.codegen.operation.GraphQLToPython.validate_value` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_فورمات_ارجس_ديفينيتيونس` | `sgqlc.codegen.operation.GraphQLToPython.format_args_definitions` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_فورمات_تيبينام_وساج` | `sgqlc.codegen.operation.GraphQLToPython.format_typename_usage` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_فورمات_سيليكتيون_ضبط` | `sgqlc.codegen.operation.GraphQLToPython.format_selection_set` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_فورمات_سيليكتيون_ضبط_فراجمينت_سبريد` | `sgqlc.codegen.operation.GraphQLToPython.format_selection_set_fragment_spread` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_فورمات_سيليكتيون_ضبط_فيلد` | `sgqlc.codegen.operation.GraphQLToPython.format_selection_set_field` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_فورمات_سيليكتيون_ضبط_ينلين_فراجمينت` | `sgqlc.codegen.operation.GraphQLToPython.format_selection_set_inline_fragment` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_فورمات_فاريابل_ديفينيتيون` | `sgqlc.codegen.operation.GraphQLToPython.format_variable_definition` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_فورمات_نوع_وساج` | `sgqlc.codegen.operation.GraphQLToPython.format_type_usage` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_ارجومينت` | `sgqlc.codegen.operation.GraphQLToPython.leave_argument` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_اسم` | `sgqlc.codegen.operation.GraphQLToPython.leave_name` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_بولين_قيمة` | `sgqlc.codegen.operation.GraphQLToPython.leave_boolean_value` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_دوكومينت` | `sgqlc.codegen.operation.GraphQLToPython.leave_document` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_سيليكتيون_ضبط` | `sgqlc.codegen.operation.GraphQLToPython.leave_selection_set` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_صحيح_قيمة` | `sgqlc.codegen.operation.GraphQLToPython.leave_int_value` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_عشري_قيمة` | `sgqlc.codegen.operation.GraphQLToPython.leave_float_value` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_فاريابل` | `sgqlc.codegen.operation.GraphQLToPython.leave_variable` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_فاريابل_ديفينيتيون` | `sgqlc.codegen.operation.GraphQLToPython.leave_variable_definition` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_فراجمينت_ديفينيتيون` | `sgqlc.codegen.operation.GraphQLToPython.leave_fragment_definition` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_فراجمينت_سبريد` | `sgqlc.codegen.operation.GraphQLToPython.leave_fragment_spread` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_فيلد` | `sgqlc.codegen.operation.GraphQLToPython.leave_field` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_قائمة_قيمة` | `sgqlc.codegen.operation.GraphQLToPython.leave_list_value` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_قائمة_نوع` | `sgqlc.codegen.operation.GraphQLToPython.leave_list_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_ناميد_نوع` | `sgqlc.codegen.operation.GraphQLToPython.leave_named_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_نص_قيمة` | `sgqlc.codegen.operation.GraphQLToPython.leave_string_value` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_نول_قيمة` | `sgqlc.codegen.operation.GraphQLToPython.leave_null_value` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_نون_نول_نوع` | `sgqlc.codegen.operation.GraphQLToPython.leave_non_null_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_وبجيكت_فيلد` | `sgqlc.codegen.operation.GraphQLToPython.leave_object_field` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_وبجيكت_قيمة` | `sgqlc.codegen.operation.GraphQLToPython.leave_object_value` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_وبيراتيون_ديفينيتيون` | `sgqlc.codegen.operation.GraphQLToPython.leave_operation_definition` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_ينلين_فراجمينت` | `sgqlc.codegen.operation.GraphQLToPython.leave_inline_fragment` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ليف_ينوم_قيمة` | `sgqlc.codegen.operation.GraphQLToPython.leave_enum_value` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ينتير_ارجومينت` | `sgqlc.codegen.operation.GraphQLToPython.enter_argument` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ينتير_فاريابل_ديفينيتيون` | `sgqlc.codegen.operation.GraphQLToPython.enter_variable_definition` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ينتير_فراجمينت_ديفينيتيون` | `sgqlc.codegen.operation.GraphQLToPython.enter_fragment_definition` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ينتير_فيلد` | `sgqlc.codegen.operation.GraphQLToPython.enter_field` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ينتير_وبجيكت_فيلد` | `sgqlc.codegen.operation.GraphQLToPython.enter_object_field` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ينتير_وبيراتيون_ديفينيتيون` | `sgqlc.codegen.operation.GraphQLToPython.enter_operation_definition` | دالة |
| `سجقلك_كوديجين_وبيراتيون_جراف_QL_إلى_بيثون_ينتير_ينلين_فراجمينت` | `sgqlc.codegen.operation.GraphQLToPython.enter_inline_fragment` | دالة |
| `سجقلك_كوديجين_وبيراتيون_حمّل_ستشيما` | `sgqlc.codegen.operation.load_schema` | دالة |
| `سجقلك_كوديجين_وبيراتيون_خطأ_قيمة` | `sgqlc.codegen.operation.FalseValue` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون` | `sgqlc.codegen.operation.SchemaValidation` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_جلب_فيلد_ارجومينت` | `sgqlc.codegen.operation.SchemaValidation.get_field_argument` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_جلب_نوع` | `sgqlc.codegen.operation.SchemaValidation.get_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_جلب_نوع_فيلد` | `sgqlc.codegen.operation.SchemaValidation.get_type_field` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_جلب_وبيراتيون_نوع` | `sgqlc.codegen.operation.SchemaValidation.get_operation_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_فاليدات_سكالار` | `sgqlc.codegen.operation.SchemaValidation.validate_scalar` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_فاليدات_فاريابل_ديفينيتيون` | `sgqlc.codegen.operation.SchemaValidation.validate_variable_definition` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_فاليدات_نوع` | `sgqlc.codegen.operation.SchemaValidation.validate_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_فاليدات_نوع_مطابقات` | `sgqlc.codegen.operation.SchemaValidation.validate_type_matches` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_فاليدات_نون_نول` | `sgqlc.codegen.operation.SchemaValidation.validate_non_null` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_فاليدات_وبجيكت` | `sgqlc.codegen.operation.SchemaValidation.validate_object` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_فاليدات_ينبوت_وبجيكت_فيلدس` | `sgqlc.codegen.operation.SchemaValidation.validate_input_object_fields` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_فاليدات_ينوم` | `sgqlc.codegen.operation.SchemaValidation.validate_enum` | دالة |
| `سجقلك_كوديجين_وبيراتيون_ستشيما_فاليداتيون_ونوراب_نوع` | `sgqlc.codegen.operation.SchemaValidation.unwrap_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_سيليكتيون_فورمات_نتيجة` | `sgqlc.codegen.operation.SelectionFormatResult` | دالة |
| `سجقلك_كوديجين_وبيراتيون_صحيح_قيمة` | `sgqlc.codegen.operation.TrueValue` | دالة |
| `سجقلك_كوديجين_وبيراتيون_فاريابل` | `sgqlc.codegen.operation.Variable` | دالة |
| `سجقلك_كوديجين_وبيراتيون_فورمات_جرافقل_نوع` | `sgqlc.codegen.operation.format_graphql_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_كود_جين` | `sgqlc.codegen.operation.CodeGen` | دالة |
| `سجقلك_كوديجين_وبيراتيون_كود_جين_اكتب` | `sgqlc.codegen.operation.CodeGen.write` | دالة |
| `سجقلك_كوديجين_وبيراتيون_كود_جين_اكتب_هيدير` | `sgqlc.codegen.operation.CodeGen.write_header` | دالة |
| `سجقلك_كوديجين_وبيراتيون_كود_جين_اكتب_وبيراتيون` | `sgqlc.codegen.operation.CodeGen.write_operation` | دالة |
| `سجقلك_كوديجين_وبيراتيون_كود_جين_اكتب_وبيراتيونس` | `sgqlc.codegen.operation.CodeGen.write_operations` | دالة |
| `سجقلك_كوديجين_وبيراتيون_مين` | `sgqlc.codegen.operation.main` | دالة |
| `سجقلك_كوديجين_وبيراتيون_نو_فاليداتيون` | `sgqlc.codegen.operation.NoValidation` | دالة |
| `سجقلك_كوديجين_وبيراتيون_نو_فاليداتيون_جلب_فيلد_ارجومينت` | `sgqlc.codegen.operation.NoValidation.get_field_argument` | دالة |
| `سجقلك_كوديجين_وبيراتيون_نو_فاليداتيون_جلب_نوع` | `sgqlc.codegen.operation.NoValidation.get_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_نو_فاليداتيون_جلب_نوع_فيلد` | `sgqlc.codegen.operation.NoValidation.get_type_field` | دالة |
| `سجقلك_كوديجين_وبيراتيون_نو_فاليداتيون_جلب_وبيراتيون_نوع` | `sgqlc.codegen.operation.NoValidation.get_operation_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_نو_فاليداتيون_فاليدات_فاريابل_ديفينيتيون` | `sgqlc.codegen.operation.NoValidation.validate_variable_definition` | دالة |
| `سجقلك_كوديجين_وبيراتيون_نو_فاليداتيون_فاليدات_نوع` | `sgqlc.codegen.operation.NoValidation.validate_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_نو_فاليداتيون_فاليدات_نوع_مطابقات` | `sgqlc.codegen.operation.NoValidation.validate_type_matches` | دالة |
| `سجقلك_كوديجين_وبيراتيون_نو_فاليداتيون_فاليدات_وبجيكت` | `sgqlc.codegen.operation.NoValidation.validate_object` | دالة |
| `سجقلك_كوديجين_وبيراتيون_نو_فاليداتيون_فاليدات_ينبوت_وبجيكت_فيلدس` | `sgqlc.codegen.operation.NoValidation.validate_input_object_fields` | دالة |
| `سجقلك_كوديجين_وبيراتيون_نو_فاليداتيون_ونوراب_نوع` | `sgqlc.codegen.operation.NoValidation.unwrap_type` | دالة |
| `سجقلك_كوديجين_وبيراتيون_نول` | `sgqlc.codegen.operation.Null` | دالة |
| `سجقلك_كوديجين_وبيراتيون_هاندل_كوماند` | `sgqlc.codegen.operation.handle_command` | دالة |
| `سجقلك_كوديجين_وبيراتيون_هل_قيمة_ريكويريد` | `sgqlc.codegen.operation.is_value_required` | دالة |
| `سجقلك_وبيراتيون_جراف_QL_يرورس` | `sgqlc.operation.GraphQLErrors` | دالة |
| `سجقلك_وبيراتيون_سيليكتور` | `sgqlc.operation.Selector` | دالة |
| `سجقلك_وبيراتيون_سيليكتيون` | `sgqlc.operation.Selection` | دالة |
| `سجقلك_وبيراتيون_سيليكتيون_قائمة` | `sgqlc.operation.SelectionList` | دالة |
| `سجقلك_وبيراتيون_فراجمينت` | `sgqlc.operation.Fragment` | دالة |
| `سجقلك_وبيراتيون_وبيراتيون` | `sgqlc.operation.Operation` | دالة |
| `سجقلك_وبيراتيون_ينلين_فراجمينت_سيليكتيون_قائمة` | `sgqlc.operation.InlineFragmentSelectionList` | دالة |
| `سجقلك_ينتروسبيكتيون_فاريابليس` | `sgqlc.introspection.variables` | دالة |
| `سجقلك_يندبوينت_أساس_JSON_ينكودير` | `sgqlc.endpoint.base.JSONEncoder` | دالة |
| `سجقلك_يندبوينت_أساس_JSON_ينكودير_افتراضي` | `sgqlc.endpoint.base.JSONEncoder.default` | دالة |
| `سجقلك_يندبوينت_أساس_أساس_يندبوينت` | `sgqlc.endpoint.base.BaseEndpoint` | دالة |
| `سجقلك_يندبوينت_أساس_أساس_يندبوينت_سنيبيت` | `sgqlc.endpoint.base.BaseEndpoint.snippet` | دالة |
| `سجقلك_يندبوينت_أساس_أضف_كويري_إلى_ورل` | `sgqlc.endpoint.base.add_query_to_url` | دالة |
| `سجقلك_يندبوينت_ريكويستس_ريكويستس_يندبوينت` | `sgqlc.endpoint.requests.RequestsEndpoint` | دالة |
| `سجقلك_يندبوينت_ريكويستس_ريكويستس_يندبوينت_جلب_هتب_بوست_ريكويست` | `sgqlc.endpoint.requests.RequestsEndpoint.get_http_post_request` | دالة |
| `سجقلك_يندبوينت_ريكويستس_ريكويستس_يندبوينت_جلب_هتب_جلب_ريكويست` | `sgqlc.endpoint.requests.RequestsEndpoint.get_http_get_request` | دالة |
| `سجقلك_يندبوينت_هتب_HTTP_يندبوينت` | `sgqlc.endpoint.http.HTTPEndpoint` | دالة |
| `سجقلك_يندبوينت_هتب_HTTP_يندبوينت_جلب_هتب_بوست_ريكويست` | `sgqlc.endpoint.http.HTTPEndpoint.get_http_post_request` | دالة |
| `سجقلك_يندبوينت_هتب_HTTP_يندبوينت_جلب_هتب_جلب_ريكويست` | `sgqlc.endpoint.http.HTTPEndpoint.get_http_get_request` | دالة |
| `سجقلك_يندبوينت_هتبكس_HTTPX_يندبوينت` | `sgqlc.endpoint.httpx.HTTPXEndpoint` | دالة |
| `سجقلك_يندبوينت_هتبكس_HTTPX_يندبوينت_جلب_هتب_بوست_ريكويست` | `sgqlc.endpoint.httpx.HTTPXEndpoint.get_http_post_request` | دالة |
| `سجقلك_يندبوينت_هتبكس_HTTPX_يندبوينت_جلب_هتب_جلب_ريكويست` | `sgqlc.endpoint.httpx.HTTPXEndpoint.get_http_get_request` | دالة |
| `سجقلك_يندبوينت_ويبسوكيت_ويب_سوكيت_يندبوينت` | `sgqlc.endpoint.websocket.WebSocketEndpoint` | دالة |
| `سجقلك_يندبوينت_ويبسوكيت_ويب_سوكيت_يندبوينت_جينيرات_يد` | `sgqlc.endpoint.websocket.WebSocketEndpoint.generate_id` | دالة |
| `سجقلك_وبيراتيون_افتراضي_AUTO_سيليكت_DEPTH` | `sgqlc.operation.DEFAULT_AUTO_SELECT_DEPTH` | ثابت |
