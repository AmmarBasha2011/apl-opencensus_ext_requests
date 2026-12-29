Last updated: 2026-12-11

# مكتبة opencensus_ext_requests للغة APL

مكتبة opencensus للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `opencensus`.

## التثبيت

```
عمار مكتبة تحميل opencensus_ext_requests
```

أو من داخل مشروعك:

```apl
استورد opencensus
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `opencensus`، فلازم تكون متسطبة:

```
pip install opencensus-ext-requests
```

## الكلمات اللي بتضيفها

**238 عنصراً عربياً** (الدوال: 211، الثوابت: 27).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `وبينسينسوس_إحصاءات_أساس_يكسبورتير_إحصاءات_يكسبورتير` | `opencensus.stats.base_exporter.StatsExporter` | دالة |
| `وبينسينسوس_إحصاءات_أساس_يكسبورتير_إحصاءات_يكسبورتير_عند_ريجيستير_عرض` | `opencensus.stats.base_exporter.StatsExporter.on_register_view` | دالة |
| `وبينسينسوس_إحصاءات_أساس_يكسبورتير_إحصاءات_يكسبورتير_يميت` | `opencensus.stats.base_exporter.StatsExporter.emit` | دالة |
| `وبينسينسوس_إحصاءات_إحصاءات_ريكوردير_إحصاءات_ريكوردير` | `opencensus.stats.stats_recorder.StatsRecorder` | دالة |
| `وبينسينسوس_إحصاءات_إحصاءات_ريكوردير_إحصاءات_ريكوردير_جديد_ميسوريمينت_طبّق` | `opencensus.stats.stats_recorder.StatsRecorder.new_measurement_map` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_آخر_قيمة_اجريجاتيون` | `opencensus.stats.aggregation.LastValueAggregation` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_آخر_قيمة_اجريجاتيون_جديد_اجريجاتيون_بيانات` | `opencensus.stats.aggregation.LastValueAggregation.new_aggregation_data` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_آخر_قيمة_اجريجاتيون_جلب_متري_نوع` | `opencensus.stats.aggregation.LastValueAggregation.get_metric_type` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_آخر_قيمة_اجريجاتيون_بيانات` | `opencensus.stats.aggregation_data.LastValueAggregationData` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_آخر_قيمة_اجريجاتيون_بيانات_أضف_عينة` | `opencensus.stats.aggregation_data.LastValueAggregationData.add_sample` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_آخر_قيمة_اجريجاتيون_بيانات_إلى_بوينت` | `opencensus.stats.aggregation_data.LastValueAggregationData.to_point` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_ديستريبوتيون_اجريجاتيون_بيانات` | `opencensus.stats.aggregation_data.DistributionAggregationData` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_ديستريبوتيون_اجريجاتيون_بيانات_أضف_عينة` | `opencensus.stats.aggregation_data.DistributionAggregationData.add_sample` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_ديستريبوتيون_اجريجاتيون_بيانات_إلى_بوينت` | `opencensus.stats.aggregation_data.DistributionAggregationData.to_point` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_ديستريبوتيون_اجريجاتيون_بيانات_ينكريمينت_بوكيت_عدد` | `opencensus.stats.aggregation_data.DistributionAggregationData.increment_bucket_count` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_عدد_اجريجاتيون_بيانات` | `opencensus.stats.aggregation_data.CountAggregationData` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_عدد_اجريجاتيون_بيانات_أضف_عينة` | `opencensus.stats.aggregation_data.CountAggregationData.add_sample` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_عدد_اجريجاتيون_بيانات_إلى_بوينت` | `opencensus.stats.aggregation_data.CountAggregationData.to_point` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_مجموع_اجريجاتيون_بيانات` | `opencensus.stats.aggregation_data.SumAggregationData` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_مجموع_اجريجاتيون_بيانات_أضف_عينة` | `opencensus.stats.aggregation_data.SumAggregationData.add_sample` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_مجموع_اجريجاتيون_بيانات_إلى_بوينت` | `opencensus.stats.aggregation_data.SumAggregationData.to_point` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_بيانات_يكسيمبلار` | `opencensus.stats.aggregation_data.Exemplar` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_ديستريبوتيون_اجريجاتيون` | `opencensus.stats.aggregation.DistributionAggregation` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_ديستريبوتيون_اجريجاتيون_جديد_اجريجاتيون_بيانات` | `opencensus.stats.aggregation.DistributionAggregation.new_aggregation_data` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_ديستريبوتيون_اجريجاتيون_جلب_متري_نوع` | `opencensus.stats.aggregation.DistributionAggregation.get_metric_type` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_عدد_اجريجاتيون` | `opencensus.stats.aggregation.CountAggregation` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_عدد_اجريجاتيون_جديد_اجريجاتيون_بيانات` | `opencensus.stats.aggregation.CountAggregation.new_aggregation_data` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_عدد_اجريجاتيون_جلب_متري_نوع` | `opencensus.stats.aggregation.CountAggregation.get_metric_type` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_مجموع_اجريجاتيون` | `opencensus.stats.aggregation.SumAggregation` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_مجموع_اجريجاتيون_جديد_اجريجاتيون_بيانات` | `opencensus.stats.aggregation.SumAggregation.new_aggregation_data` | دالة |
| `وبينسينسوس_إحصاءات_اجريجاتيون_مجموع_اجريجاتيون_جلب_متري_نوع` | `opencensus.stats.aggregation.SumAggregation.get_metric_type` | دالة |
| `وبينسينسوس_إحصاءات_بوكيت_باونداريس_بوكيت_باونداريس` | `opencensus.stats.bucket_boundaries.BucketBoundaries` | دالة |
| `وبينسينسوس_إحصاءات_بوكيت_باونداريس_بوكيت_باونداريس_هل_فاليد_باونداريس` | `opencensus.stats.bucket_boundaries.BucketBoundaries.is_valid_boundaries` | دالة |
| `وبينسينسوس_إحصاءات_عرض_بيانات_عرض_بيانات` | `opencensus.stats.view_data.ViewData` | دالة |
| `وبينسينسوس_إحصاءات_عرض_بيانات_عرض_بيانات_بدء` | `opencensus.stats.view_data.ViewData.start` | دالة |
| `وبينسينسوس_إحصاءات_عرض_بيانات_عرض_بيانات_جلب_تاج_قيم` | `opencensus.stats.view_data.ViewData.get_tag_values` | دالة |
| `وبينسينسوس_إحصاءات_عرض_بيانات_عرض_بيانات_ريكورد` | `opencensus.stats.view_data.ViewData.record` | دالة |
| `وبينسينسوس_إحصاءات_عرض_بيانات_عرض_بيانات_نهاية` | `opencensus.stats.view_data.ViewData.end` | دالة |
| `وبينسينسوس_إحصاءات_عرض_عرض` | `opencensus.stats.view.View` | دالة |
| `وبينسينسوس_إحصاءات_عرض_عرض_جديد_اجريجاتيون_بيانات` | `opencensus.stats.view.View.new_aggregation_data` | دالة |
| `وبينسينسوس_إحصاءات_عرض_عرض_جلب_متري_ديسكريبتور` | `opencensus.stats.view.View.get_metric_descriptor` | دالة |
| `وبينسينسوس_إحصاءات_عرض_ماناجير_عرض_ماناجير` | `opencensus.stats.view_manager.ViewManager` | دالة |
| `وبينسينسوس_إحصاءات_عرض_ماناجير_عرض_ماناجير_جلب_عرض` | `opencensus.stats.view_manager.ViewManager.get_view` | دالة |
| `وبينسينسوس_إحصاءات_عرض_ماناجير_عرض_ماناجير_جلب_كل_يكسبورتيد_عروض` | `opencensus.stats.view_manager.ViewManager.get_all_exported_views` | دالة |
| `وبينسينسوس_إحصاءات_عرض_ماناجير_عرض_ماناجير_ريجيستير_عرض` | `opencensus.stats.view_manager.ViewManager.register_view` | دالة |
| `وبينسينسوس_إحصاءات_عرض_ماناجير_عرض_ماناجير_ريجيستير_يكسبورتير` | `opencensus.stats.view_manager.ViewManager.register_exporter` | دالة |
| `وبينسينسوس_إحصاءات_عرض_ماناجير_عرض_ماناجير_ونريجيستير_يكسبورتير` | `opencensus.stats.view_manager.ViewManager.unregister_exporter` | دالة |
| `وبينسينسوس_إحصاءات_متري_وتيلس_جلب_لابيل_قيم` | `opencensus.stats.metric_utils.get_label_values` | دالة |
| `وبينسينسوس_إحصاءات_متري_وتيلس_عرض_بيانات_إلى_متري` | `opencensus.stats.metric_utils.view_data_to_metric` | دالة |
| `وبينسينسوس_إحصاءات_متري_وتيلس_هل_جاوج` | `opencensus.stats.metric_utils.is_gauge` | دالة |
| `وبينسينسوس_إحصاءات_ميسور_أساس_ميسور` | `opencensus.stats.measure.BaseMeasure` | دالة |
| `وبينسينسوس_إحصاءات_ميسور_إلى_عرض_طبّق_ميسور_إلى_عرض_طبّق` | `opencensus.stats.measure_to_view_map.MeasureToViewMap` | دالة |
| `وبينسينسوس_إحصاءات_ميسور_إلى_عرض_طبّق_ميسور_إلى_عرض_طبّق_انسخ_اند_فيناليز_عرض_بيانات` | `opencensus.stats.measure_to_view_map.MeasureToViewMap.copy_and_finalize_view_data` | دالة |
| `وبينسينسوس_إحصاءات_ميسور_إلى_عرض_طبّق_ميسور_إلى_عرض_طبّق_جلب_عرض` | `opencensus.stats.measure_to_view_map.MeasureToViewMap.get_view` | دالة |
| `وبينسينسوس_إحصاءات_ميسور_إلى_عرض_طبّق_ميسور_إلى_عرض_طبّق_جلب_ميتريكس` | `opencensus.stats.measure_to_view_map.MeasureToViewMap.get_metrics` | دالة |
| `وبينسينسوس_إحصاءات_ميسور_إلى_عرض_طبّق_ميسور_إلى_عرض_طبّق_ريجيستير_عرض` | `opencensus.stats.measure_to_view_map.MeasureToViewMap.register_view` | دالة |
| `وبينسينسوس_إحصاءات_ميسور_إلى_عرض_طبّق_ميسور_إلى_عرض_طبّق_ريكورد` | `opencensus.stats.measure_to_view_map.MeasureToViewMap.record` | دالة |
| `وبينسينسوس_إحصاءات_ميسور_إلى_عرض_طبّق_ميسور_إلى_عرض_طبّق_صفّي_يكسبورتيد_عروض` | `opencensus.stats.measure_to_view_map.MeasureToViewMap.filter_exported_views` | دالة |
| `وبينسينسوس_إحصاءات_ميسور_إلى_عرض_طبّق_ميسور_إلى_عرض_طبّق_يكسبورت` | `opencensus.stats.measure_to_view_map.MeasureToViewMap.export` | دالة |
| `وبينسينسوس_إحصاءات_ميسور_ميسور_صحيح` | `opencensus.stats.measure.MeasureInt` | دالة |
| `وبينسينسوس_إحصاءات_ميسور_ميسور_عشري` | `opencensus.stats.measure.MeasureFloat` | دالة |
| `وبينسينسوس_إحصاءات_ميسوريمينت_طبّق_ميسوريمينت_طبّق` | `opencensus.stats.measurement_map.MeasurementMap` | دالة |
| `وبينسينسوس_إحصاءات_ميسوريمينت_طبّق_ميسوريمينت_طبّق_ريكورد` | `opencensus.stats.measurement_map.MeasurementMap.record` | دالة |
| `وبينسينسوس_إحصاءات_ميسوريمينت_طبّق_ميسوريمينت_طبّق_ميسور_بوت_اتاتشمينت` | `opencensus.stats.measurement_map.MeasurementMap.measure_put_attachment` | دالة |
| `وبينسينسوس_إحصاءات_ميسوريمينت_طبّق_ميسوريمينت_طبّق_ميسور_صحيح_بوت` | `opencensus.stats.measurement_map.MeasurementMap.measure_int_put` | دالة |
| `وبينسينسوس_إحصاءات_ميسوريمينت_طبّق_ميسوريمينت_طبّق_ميسور_عشري_بوت` | `opencensus.stats.measurement_map.MeasurementMap.measure_float_put` | دالة |
| `وبينسينسوس_إحصاءات_ميسوريمينت_ميسوريمينت` | `opencensus.stats.measurement.Measurement` | دالة |
| `وبينسينسوس_إحصاءات_ميسوريمينت_ميسوريمينت_صحيح` | `opencensus.stats.measurement.MeasurementInt` | دالة |
| `وبينسينسوس_إحصاءات_ميسوريمينت_ميسوريمينت_عشري` | `opencensus.stats.measurement.MeasurementFloat` | دالة |
| `وبينسينسوس_إحصاءات_يكسيكوتيون_كونتيكست_امسح` | `opencensus.stats.execution_context.clear` | دالة |
| `وبينسينسوس_إحصاءات_يكسيكوتيون_كونتيكست_جلب_ميسور_إلى_عرض_طبّق` | `opencensus.stats.execution_context.get_measure_to_view_map` | دالة |
| `وبينسينسوس_إحصاءات_يكسيكوتيون_كونتيكست_ضبط_ميسور_إلى_عرض_طبّق` | `opencensus.stats.execution_context.set_measure_to_view_map` | دالة |
| `وبينسينسوس_تاجس_بروباجاتيون_بيناري_سيرياليزير_بيناري_سيرياليزير` | `opencensus.tags.propagation.binary_serializer.BinarySerializer` | دالة |
| `وبينسينسوس_تاجس_بروباجاتيون_بيناري_سيرياليزير_بيناري_سيرياليزير_إلى_بيت_اري` | `opencensus.tags.propagation.binary_serializer.BinarySerializer.to_byte_array` | دالة |
| `وبينسينسوس_تاجس_بروباجاتيون_بيناري_سيرياليزير_بيناري_سيرياليزير_فروم_بيت_اري` | `opencensus.tags.propagation.binary_serializer.BinarySerializer.from_byte_array` | دالة |
| `وبينسينسوس_تاجس_تاج_تاج` | `opencensus.tags.tag.Tag` | دالة |
| `وبينسينسوس_تاجس_تاج_طبّق_تاج_طبّق` | `opencensus.tags.tag_map.TagMap` | دالة |
| `وبينسينسوس_تاجس_تاج_طبّق_تاج_طبّق_أدرج` | `opencensus.tags.tag_map.TagMap.insert` | دالة |
| `وبينسينسوس_تاجس_تاج_طبّق_تاج_طبّق_احذف` | `opencensus.tags.tag_map.TagMap.delete` | دالة |
| `وبينسينسوس_تاجس_تاج_طبّق_تاج_طبّق_تاج_مفتاح_يكسيستس` | `opencensus.tags.tag_map.TagMap.tag_key_exists` | دالة |
| `وبينسينسوس_تاجس_تاج_طبّق_تاج_طبّق_جلب_قيمة` | `opencensus.tags.tag_map.TagMap.get_value` | دالة |
| `وبينسينسوس_تاجس_تاج_طبّق_تاج_طبّق_حدّث` | `opencensus.tags.tag_map.TagMap.update` | دالة |
| `وبينسينسوس_تاجس_تاج_قيمة_تاج_قيمة` | `opencensus.tags.tag_value.TagValue` | دالة |
| `وبينسينسوس_تاجس_تاج_مفتاح_تاج_مفتاح` | `opencensus.tags.tag_key.TagKey` | دالة |
| `وبينسينسوس_تاجس_فاليداتيون_هل_فاليد_تاج_اسم` | `opencensus.tags.validation.is_valid_tag_name` | دالة |
| `وبينسينسوس_تاجس_فاليداتيون_هل_فاليد_تاج_قيمة` | `opencensus.tags.validation.is_valid_tag_value` | دالة |
| `وبينسينسوس_تاجس_فاليداتيون_هل_ليجال_تشارس` | `opencensus.tags.validation.is_legal_chars` | دالة |
| `وبينسينسوس_كومون_باكبورتس_ضعيف_ميثود` | `opencensus.common.backports.WeakMethod` | دالة |
| `وبينسينسوس_كومون_ترانسبورتس_أساس_ترانسبورت` | `opencensus.common.transports.base.Transport` | دالة |
| `وبينسينسوس_كومون_ترانسبورتس_أساس_ترانسبورت_فلوش` | `opencensus.common.transports.base.Transport.flush` | دالة |
| `وبينسينسوس_كومون_ترانسبورتس_أساس_ترانسبورت_يكسبورت` | `opencensus.common.transports.base.Transport.export` | دالة |
| `وبينسينسوس_كومون_ريساورك_بارس_لابيلس` | `opencensus.common.resource.parse_labels` | دالة |
| `وبينسينسوس_كومون_ريساورك_تشيك_اسي_256` | `opencensus.common.resource.check_ascii_256` | دالة |
| `وبينسينسوس_كومون_ريساورك_جلب_فروم_ينف` | `opencensus.common.resource.get_from_env` | دالة |
| `وبينسينسوس_كومون_ريساورك_ريساورك` | `opencensus.common.resource.Resource` | دالة |
| `وبينسينسوس_كومون_ريساورك_ريساورك_جلب_لابيلس` | `opencensus.common.resource.Resource.get_labels` | دالة |
| `وبينسينسوس_كومون_ريساورك_ريساورك_جلب_نوع` | `opencensus.common.resource.Resource.get_type` | دالة |
| `وبينسينسوس_كومون_ريساورك_ريساورك_ميرج` | `opencensus.common.resource.Resource.merge` | دالة |
| `وبينسينسوس_كومون_ريساورك_ميرج_ريساورسيس` | `opencensus.common.resource.merge_resources` | دالة |
| `وبينسينسوس_كومون_ريساورك_ونكوت` | `opencensus.common.resource.unquote` | دالة |
| `وبينسينسوس_كومون_ستشيدول_بيريوديك_تاسك` | `opencensus.common.schedule.PeriodicTask` | دالة |
| `وبينسينسوس_كومون_ستشيدول_بيريوديك_تاسك_شغّل` | `opencensus.common.schedule.PeriodicTask.run` | دالة |
| `وبينسينسوس_كومون_ستشيدول_بيريوديك_تاسك_كانسيل` | `opencensus.common.schedule.PeriodicTask.cancel` | دالة |
| `وبينسينسوس_كومون_ستشيدول_كويوي` | `opencensus.common.schedule.Queue` | دالة |
| `وبينسينسوس_كومون_ستشيدول_كويوي_بوت` | `opencensus.common.schedule.Queue.put` | دالة |
| `وبينسينسوس_كومون_ستشيدول_كويوي_بوتس` | `opencensus.common.schedule.Queue.puts` | دالة |
| `وبينسينسوس_كومون_ستشيدول_كويوي_جيتس` | `opencensus.common.schedule.Queue.gets` | دالة |
| `وبينسينسوس_كومون_ستشيدول_كويوي_فلوش` | `opencensus.common.schedule.Queue.flush` | دالة |
| `وبينسينسوس_كومون_ستشيدول_كويوي_هل_يمبتي` | `opencensus.common.schedule.Queue.is_empty` | دالة |
| `وبينسينسوس_كومون_ستشيدول_كويوي_يفينت` | `opencensus.common.schedule.QueueEvent` | دالة |
| `وبينسينسوس_كومون_ستشيدول_كويوي_يفينت_انتظار` | `opencensus.common.schedule.QueueEvent.wait` | دالة |
| `وبينسينسوس_كومون_ستشيدول_كويوي_يفينت_ضبط` | `opencensus.common.schedule.QueueEvent.set` | دالة |
| `وبينسينسوس_كومون_ستشيدول_كويوي_يكسيت_يفينت` | `opencensus.common.schedule.QueueExitEvent` | دالة |
| `وبينسينسوس_كومون_كونفيجوراتيون_حمّل` | `opencensus.common.configuration.load` | دالة |
| `وبينسينسوس_كومون_كونفيجوراتيون_ناميسباك` | `opencensus.common.configuration.Namespace` | دالة |
| `وبينسينسوس_كومون_كونفيجوراتيون_ناميسباك_يفال` | `opencensus.common.configuration.Namespace.eval` | دالة |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_اوس_يدينتيتي_دوك_وتيلس_اوس_يدينتيتي_دوكومينت_وتيلس` | `opencensus.common.monitored_resource.aws_identity_doc_utils.AwsIdentityDocumentUtils` | دالة |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_اوس_يدينتيتي_دوك_وتيلس_اوس_يدينتيتي_دوكومينت_وتيلس_جلب_اوس_ميتاداتا` | `opencensus.common.monitored_resource.aws_identity_doc_utils.AwsIdentityDocumentUtils.get_aws_metadata` | دالة |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_اوس_يدينتيتي_دوك_وتيلس_اوس_يدينتيتي_دوكومينت_وتيلس_هل_رونينج_عند_اوس` | `opencensus.common.monitored_resource.aws_identity_doc_utils.AwsIdentityDocumentUtils.is_running_on_aws` | دالة |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_جكب_ميتاداتا_إعداد_جكب_ميتاداتا_إعداد` | `opencensus.common.monitored_resource.gcp_metadata_config.GcpMetadataConfig` | دالة |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_جكب_ميتاداتا_إعداد_جكب_ميتاداتا_إعداد_جلب_اتريبوت` | `opencensus.common.monitored_resource.gcp_metadata_config.GcpMetadataConfig.get_attribute` | دالة |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_جكب_ميتاداتا_إعداد_جكب_ميتاداتا_إعداد_جلب_جك_ميتاداتا` | `opencensus.common.monitored_resource.gcp_metadata_config.GcpMetadataConfig.get_gce_metadata` | دالة |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_جكب_ميتاداتا_إعداد_جكب_ميتاداتا_إعداد_هل_رونينج_عند_جكب` | `opencensus.common.monitored_resource.gcp_metadata_config.GcpMetadataConfig.is_running_on_gcp` | دالة |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_ك_8_س_وتيلس_جلب_ك_8_س_ميتاداتا` | `opencensus.common.monitored_resource.k8s_utils.get_k8s_metadata` | دالة |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_ك_8_س_وتيلس_هل_ك_8_س_ينفيرونمينت` | `opencensus.common.monitored_resource.k8s_utils.is_k8s_environment` | دالة |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_مونيتوريد_ريساورك_جلب_ينستانك` | `opencensus.common.monitored_resource.monitored_resource.get_instance` | دالة |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_مونيتوريد_ريساورك_هل_اوس_ينفيرونمينت` | `opencensus.common.monitored_resource.monitored_resource.is_aws_environment` | دالة |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_مونيتوريد_ريساورك_هل_جك_ينفيرونمينت` | `opencensus.common.monitored_resource.monitored_resource.is_gce_environment` | دالة |
| `وبينسينسوس_كومون_هتب_هاندلير_جلب_ريكويست` | `opencensus.common.http_handler.get_request` | دالة |
| `وبينسينسوس_كومون_وتيلس_إلى_يسو_نص` | `opencensus.common.utils.to_iso_str` | دالة |
| `وبينسينسوس_كومون_وتيلس_تشيك_نص_طول` | `opencensus.common.utils.check_str_length` | دالة |
| `وبينسينسوس_كومون_وتيلس_تيميستامب_إلى_ميكروسيكوندس` | `opencensus.common.utils.timestamp_to_microseconds` | دالة |
| `وبينسينسوس_كومون_وتيلس_جلب_ترونكاتابل_نص` | `opencensus.common.utils.get_truncatable_str` | دالة |
| `وبينسينسوس_كومون_وتيلس_جلب_ويكريف` | `opencensus.common.utils.get_weakref` | دالة |
| `وبينسينسوس_كومون_وتيلس_نافذة` | `opencensus.common.utils.window` | دالة |
| `وبينسينسوس_كومون_وتيلس_ونيق` | `opencensus.common.utils.uniq` | دالة |
| `وبينسينسوس_كومون_وتيلس_يونيق` | `opencensus.common.utils.iuniq` | دالة |
| `وبينسينسوس_ميتريكس_لابيل_قيمة_لابيل_قيمة` | `opencensus.metrics.label_value.LabelValue` | دالة |
| `وبينسينسوس_ميتريكس_لابيل_مفتاح_لابيل_مفتاح` | `opencensus.metrics.label_key.LabelKey` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_بوينت_بوينت` | `opencensus.metrics.export.point.Point` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_أساس_جاوج` | `opencensus.metrics.export.gauge.BaseGauge` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_أساس_جاوج_احذف_افتراضي_وقت_سيريس` | `opencensus.metrics.export.gauge.BaseGauge.remove_default_time_series` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_أساس_جاوج_احذف_وقت_سيريس` | `opencensus.metrics.export.gauge.BaseGauge.remove_time_series` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_أساس_جاوج_امسح` | `opencensus.metrics.export.gauge.BaseGauge.clear` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_أساس_جاوج_جلب_متري` | `opencensus.metrics.export.gauge.BaseGauge.get_metric` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج` | `opencensus.metrics.export.gauge.Gauge` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت` | `opencensus.metrics.export.gauge.GaugePoint` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت_إلى_بوينت_قيمة` | `opencensus.metrics.export.gauge.GaugePoint.to_point_value` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت_جلب_قيمة` | `opencensus.metrics.export.gauge.GaugePoint.get_value` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت_داوبل` | `opencensus.metrics.export.gauge.GaugePointDouble` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت_داوبل_أضف` | `opencensus.metrics.export.gauge.GaugePointDouble.add` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت_داوبل_إلى_بوينت_قيمة` | `opencensus.metrics.export.gauge.GaugePointDouble.to_point_value` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت_داوبل_جلب_قيمة` | `opencensus.metrics.export.gauge.GaugePointDouble.get_value` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت_داوبل_ضبط` | `opencensus.metrics.export.gauge.GaugePointDouble.set` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت_لونج` | `opencensus.metrics.export.gauge.GaugePointLong` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت_لونج_أضف` | `opencensus.metrics.export.gauge.GaugePointLong.add` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت_لونج_إلى_بوينت_قيمة` | `opencensus.metrics.export.gauge.GaugePointLong.to_point_value` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت_لونج_جلب_قيمة` | `opencensus.metrics.export.gauge.GaugePointLong.get_value` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_بوينت_لونج_ضبط` | `opencensus.metrics.export.gauge.GaugePointLong.set` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_جلب_ور_إنشاء_افتراضي_وقت_سيريس` | `opencensus.metrics.export.gauge.Gauge.get_or_create_default_time_series` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جاوج_جلب_ور_إنشاء_وقت_سيريس` | `opencensus.metrics.export.gauge.Gauge.get_or_create_time_series` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_جلب_تيميسيريس_قائمة` | `opencensus.metrics.export.gauge.get_timeseries_list` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_داوبل_جاوج` | `opencensus.metrics.export.gauge.DoubleGauge` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_داوبل_جاوج_ميكسين` | `opencensus.metrics.export.gauge.DoubleGaugeMixin` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_ديريفيد_جاوج` | `opencensus.metrics.export.gauge.DerivedGauge` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_ديريفيد_جاوج_إنشاء_افتراضي_وقت_سيريس` | `opencensus.metrics.export.gauge.DerivedGauge.create_default_time_series` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_ديريفيد_جاوج_إنشاء_وقت_سيريس` | `opencensus.metrics.export.gauge.DerivedGauge.create_time_series` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_ديريفيد_جاوج_بوينت` | `opencensus.metrics.export.gauge.DerivedGaugePoint` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_ديريفيد_جاوج_بوينت_إلى_بوينت_قيمة` | `opencensus.metrics.export.gauge.DerivedGaugePoint.to_point_value` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_ديريفيد_جاوج_بوينت_جلب_قيمة` | `opencensus.metrics.export.gauge.DerivedGaugePoint.get_value` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_ديريفيد_داوبل_جاوج` | `opencensus.metrics.export.gauge.DerivedDoubleGauge` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_ديريفيد_لونج_جاوج` | `opencensus.metrics.export.gauge.DerivedLongGauge` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_ريجيستري` | `opencensus.metrics.export.gauge.Registry` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_ريجيستري_أضف_جاوج` | `opencensus.metrics.export.gauge.Registry.add_gauge` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_ريجيستري_جلب_ميتريكس` | `opencensus.metrics.export.gauge.Registry.get_metrics` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_لونج_جاوج` | `opencensus.metrics.export.gauge.LongGauge` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_جاوج_لونج_جاوج_ميكسين` | `opencensus.metrics.export.gauge.LongGaugeMixin` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_سوماري_تشيك_عدد_اند_مجموع` | `opencensus.metrics.export.summary.check_count_and_sum` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_سوماري_سنابشوت` | `opencensus.metrics.export.summary.Snapshot` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_سوماري_سوماري` | `opencensus.metrics.export.summary.Summary` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_سوماري_قيمة_عند_بيرسينتيل` | `opencensus.metrics.export.summary.ValueAtPercentile` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_قيمة_بوكيت` | `opencensus.metrics.export.value.Bucket` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_قيمة_بوكيت_خيارات` | `opencensus.metrics.export.value.BucketOptions` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_قيمة_قيمة_داوبل` | `opencensus.metrics.export.value.ValueDouble` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_قيمة_قيمة_ديستريبوتيون` | `opencensus.metrics.export.value.ValueDistribution` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_قيمة_قيمة_سوماري` | `opencensus.metrics.export.value.ValueSummary` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_قيمة_قيمة_لونج` | `opencensus.metrics.export.value.ValueLong` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_قيمة_يكسبليسيت` | `opencensus.metrics.export.value.Explicit` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_قيمة_يكسيمبلار` | `opencensus.metrics.export.value.Exemplar` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_كومولاتيف_داوبل_كومولاتيف` | `opencensus.metrics.export.cumulative.DoubleCumulative` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_كومولاتيف_داوبل_كومولاتيف_ميكسين` | `opencensus.metrics.export.cumulative.DoubleCumulativeMixin` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_كومولاتيف_ديريفيد_داوبل_كومولاتيف` | `opencensus.metrics.export.cumulative.DerivedDoubleCumulative` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_كومولاتيف_ديريفيد_لونج_كومولاتيف` | `opencensus.metrics.export.cumulative.DerivedLongCumulative` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_كومولاتيف_كومولاتيف_بوينت_داوبل` | `opencensus.metrics.export.cumulative.CumulativePointDouble` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_كومولاتيف_كومولاتيف_بوينت_داوبل_أضف` | `opencensus.metrics.export.cumulative.CumulativePointDouble.add` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_كومولاتيف_كومولاتيف_بوينت_لونج` | `opencensus.metrics.export.cumulative.CumulativePointLong` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_كومولاتيف_كومولاتيف_بوينت_لونج_أضف` | `opencensus.metrics.export.cumulative.CumulativePointLong.add` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_كومولاتيف_لونج_كومولاتيف` | `opencensus.metrics.export.cumulative.LongCumulative` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_كومولاتيف_لونج_كومولاتيف_ميكسين` | `opencensus.metrics.export.cumulative.LongCumulativeMixin` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_برودوسير_متري_برودوسير` | `opencensus.metrics.export.metric_producer.MetricProducer` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_برودوسير_متري_برودوسير_جلب_ميتريكس` | `opencensus.metrics.export.metric_producer.MetricProducer.get_metrics` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_برودوسير_متري_برودوسير_ماناجير` | `opencensus.metrics.export.metric_producer.MetricProducerManager` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_برودوسير_متري_برودوسير_ماناجير_أضف` | `opencensus.metrics.export.metric_producer.MetricProducerManager.add` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_برودوسير_متري_برودوسير_ماناجير_احذف` | `opencensus.metrics.export.metric_producer.MetricProducerManager.remove` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_برودوسير_متري_برودوسير_ماناجير_جلب_كل` | `opencensus.metrics.export.metric_producer.MetricProducerManager.get_all` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_ديسكريبتور_متري_ديسكريبتور` | `opencensus.metrics.export.metric_descriptor.MetricDescriptor` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_ديسكريبتور_متري_ديسكريبتور_نوع` | `opencensus.metrics.export.metric_descriptor.MetricDescriptorType` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_ديسكريبتور_متري_ديسكريبتور_نوع_إلى_نوع_كلاس` | `opencensus.metrics.export.metric_descriptor.MetricDescriptorType.to_type_class` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_متري` | `opencensus.metrics.export.metric.Metric` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_وقت_سيريس_وقت_سيريس` | `opencensus.metrics.export.time_series.TimeSeries` | دالة |
| `وبينسينسوس_ميتريكس_يكسبورت_وقت_سيريس_وقت_سيريس_تشيك_بوينتس_نوع` | `opencensus.metrics.export.time_series.TimeSeries.check_points_type` | دالة |
| `وبينسينسوس_تاجس_بروباجاتيون_بيناري_سيرياليزير_TAG_FIELD_ID` | `opencensus.tags.propagation.binary_serializer.TAG_FIELD_ID` | ثابت |
| `وبينسينسوس_تاجس_بروباجاتيون_بيناري_سيرياليزير_TAG_MAP_سيرياليزيد_SIZE_LIMIT` | `opencensus.tags.propagation.binary_serializer.TAG_MAP_SERIALIZED_SIZE_LIMIT` | ثابت |
| `وبينسينسوس_تاجس_بروباجاتيون_بيناري_سيرياليزير_UTF8` | `opencensus.tags.propagation.binary_serializer.UTF8` | ثابت |
| `وبينسينسوس_تاجس_بروباجاتيون_بيناري_سيرياليزير_فيرسيون_ID` | `opencensus.tags.propagation.binary_serializer.VERSION_ID` | ثابت |
| `وبينسينسوس_كومون_ريساورك_OC_ريساورك_TYPE` | `opencensus.common.resource.OC_RESOURCE_TYPE` | ثابت |
| `وبينسينسوس_كومون_ريساورك_OC_ريساورك_لابيلس` | `opencensus.common.resource.OC_RESOURCE_LABELS` | ثابت |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_اوس_يدينتيتي_دوك_وتيلس_اكاونت_ID_KEY` | `opencensus.common.monitored_resource.aws_identity_doc_utils.ACCOUNT_ID_KEY` | ثابت |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_اوس_يدينتيتي_دوك_وتيلس_ريجيون_KEY` | `opencensus.common.monitored_resource.aws_identity_doc_utils.REGION_KEY` | ثابت |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_اوس_يدينتيتي_دوك_وتيلس_ينستانك_ID_KEY` | `opencensus.common.monitored_resource.aws_identity_doc_utils.INSTANCE_ID_KEY` | ثابت |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_جكب_ميتاداتا_إعداد_ZONE_KEY` | `opencensus.common.monitored_resource.gcp_metadata_config.ZONE_KEY` | ثابت |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_جكب_ميتاداتا_إعداد_بروجيكت_ID_KEY` | `opencensus.common.monitored_resource.gcp_metadata_config.PROJECT_ID_KEY` | ثابت |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_جكب_ميتاداتا_إعداد_كلوستير_NAME_KEY` | `opencensus.common.monitored_resource.gcp_metadata_config.CLUSTER_NAME_KEY` | ثابت |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_جكب_ميتاداتا_إعداد_ينستانك_ID_KEY` | `opencensus.common.monitored_resource.gcp_metadata_config.INSTANCE_ID_KEY` | ثابت |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_ك_8_س_وتيلس_POD_NAME_KEY` | `opencensus.common.monitored_resource.k8s_utils.POD_NAME_KEY` | ثابت |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_ك_8_س_وتيلس_كلوستير_NAME_KEY` | `opencensus.common.monitored_resource.k8s_utils.CLUSTER_NAME_KEY` | ثابت |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_ك_8_س_وتيلس_كونتينير_NAME_KEY` | `opencensus.common.monitored_resource.k8s_utils.CONTAINER_NAME_KEY` | ثابت |
| `وبينسينسوس_كومون_مونيتوريد_ريساورك_ك_8_س_وتيلس_ناميسباك_NAME_KEY` | `opencensus.common.monitored_resource.k8s_utils.NAMESPACE_NAME_KEY` | ثابت |
| `وبينسينسوس_كومون_وتيلس_ISO_تاريخ_ووقت_REGEX` | `opencensus.common.utils.ISO_DATETIME_REGEX` | ثابت |
| `وبينسينسوس_كومون_وتيلس_MAX_طول` | `opencensus.common.utils.MAX_LENGTH` | ثابت |
| `وبينسينسوس_كومون_وتيلس_UTF8` | `opencensus.common.utils.UTF8` | ثابت |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_ديسكريبتور_متري_ديسكريبتور_نوع_GAUGE_INT64` | `opencensus.metrics.export.metric_descriptor.MetricDescriptorType.GAUGE_INT64` | ثابت |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_ديسكريبتور_متري_ديسكريبتور_نوع_GAUGE_داوبل` | `opencensus.metrics.export.metric_descriptor.MetricDescriptorType.GAUGE_DOUBLE` | ثابت |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_ديسكريبتور_متري_ديسكريبتور_نوع_GAUGE_ديستريبوتيون` | `opencensus.metrics.export.metric_descriptor.MetricDescriptorType.GAUGE_DISTRIBUTION` | ثابت |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_ديسكريبتور_متري_ديسكريبتور_نوع_سوماري` | `opencensus.metrics.export.metric_descriptor.MetricDescriptorType.SUMMARY` | ثابت |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_ديسكريبتور_متري_ديسكريبتور_نوع_كومولاتيف_INT64` | `opencensus.metrics.export.metric_descriptor.MetricDescriptorType.CUMULATIVE_INT64` | ثابت |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_ديسكريبتور_متري_ديسكريبتور_نوع_كومولاتيف_داوبل` | `opencensus.metrics.export.metric_descriptor.MetricDescriptorType.CUMULATIVE_DOUBLE` | ثابت |
| `وبينسينسوس_ميتريكس_يكسبورت_متري_ديسكريبتور_متري_ديسكريبتور_نوع_كومولاتيف_ديستريبوتيون` | `opencensus.metrics.export.metric_descriptor.MetricDescriptorType.CUMULATIVE_DISTRIBUTION` | ثابت |
