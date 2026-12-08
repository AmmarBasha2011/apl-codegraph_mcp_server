# مكتبة codegraph_mcp_server للغة APL

مكتبة codegraph_mcp للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `codegraph_mcp`.

## التثبيت

```
عمار مكتبة تحميل codegraph_mcp_server
```

أو من داخل مشروعك:

```apl
استورد codegraph_mcp
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `codegraph_mcp`، فلازم تكون متسطبة:

```
pip install codegraph-mcp-server
```

## الكلمات اللي بتضيفها

**223 عنصراً عربياً** (الدوال: 198، الثوابت: 25).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كوديجراف_مكب_إعداد_إعداد` | `codegraph_mcp.config.Config` | دالة |
| `كوديجراف_مكب_إعداد_إعداد_إلى_قاموس` | `codegraph_mcp.config.Config.to_dict` | دالة |
| `كوديجراف_مكب_إعداد_إعداد_فروم_ملف` | `codegraph_mcp.config.Config.from_file` | دالة |
| `كوديجراف_مكب_إعداد_إعداد_فروم_ينف` | `codegraph_mcp.config.Config.from_env` | دالة |
| `كوديجراف_مكب_إعداد_بارسير_إعداد` | `codegraph_mcp.config.ParserConfig` | دالة |
| `كوديجراف_مكب_إعداد_جراف_إعداد` | `codegraph_mcp.config.GraphConfig` | دالة |
| `كوديجراف_مكب_إعداد_ستوراج_إعداد` | `codegraph_mcp.config.StorageConfig` | دالة |
| `كوديجراف_مكب_إعداد_سيرفير_إعداد` | `codegraph_mcp.config.ServerConfig` | دالة |
| `كوديجراف_مكب_إعداد_سيمانتيك_إعداد` | `codegraph_mcp.config.SemanticConfig` | دالة |
| `كوديجراف_مكب_ستوراج_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ينتري` | `codegraph_mcp.storage.cache.CacheEntry` | دالة |
| `كوديجراف_مكب_ستوراج_ذاكرة_مؤقتة_ملف_ذاكرة_مؤقتة` | `codegraph_mcp.storage.cache.FileCache` | دالة |
| `كوديجراف_مكب_ستوراج_ذاكرة_مؤقتة_ملف_ذاكرة_مؤقتة_احذف` | `codegraph_mcp.storage.cache.FileCache.delete` | دالة |
| `كوديجراف_مكب_ستوراج_ذاكرة_مؤقتة_ملف_ذاكرة_مؤقتة_امسح` | `codegraph_mcp.storage.cache.FileCache.clear` | دالة |
| `كوديجراف_مكب_ستوراج_ذاكرة_مؤقتة_ملف_ذاكرة_مؤقتة_جلب` | `codegraph_mcp.storage.cache.FileCache.get` | دالة |
| `كوديجراف_مكب_ستوراج_ذاكرة_مؤقتة_ملف_ذاكرة_مؤقتة_جلب_إحصاءات` | `codegraph_mcp.storage.cache.FileCache.get_stats` | دالة |
| `كوديجراف_مكب_ستوراج_ذاكرة_مؤقتة_ملف_ذاكرة_مؤقتة_ضبط` | `codegraph_mcp.storage.cache.FileCache.set` | دالة |
| `كوديجراف_مكب_ستوراج_ذاكرة_مؤقتة_ملف_ذاكرة_مؤقتة_كلينوب_منتهي` | `codegraph_mcp.storage.cache.FileCache.cleanup_expired` | دالة |
| `كوديجراف_مكب_ستوراج_سقليت_SQ_ليت_ستوراج` | `codegraph_mcp.storage.sqlite.SQLiteStorage` | دالة |
| `كوديجراف_مكب_ستوراج_سقليت_SQ_ليت_ستوراج_أغلق` | `codegraph_mcp.storage.sqlite.SQLiteStorage.close` | دالة |
| `كوديجراف_مكب_ستوراج_سقليت_SQ_ليت_ستوراج_جلب_تابل_إحصاءات` | `codegraph_mcp.storage.sqlite.SQLiteStorage.get_table_stats` | دالة |
| `كوديجراف_مكب_ستوراج_سقليت_SQ_ليت_ستوراج_فاكوم` | `codegraph_mcp.storage.sqlite.SQLiteStorage.vacuum` | دالة |
| `كوديجراف_مكب_ستوراج_سقليت_SQ_ليت_ستوراج_فيتش_كل` | `codegraph_mcp.storage.sqlite.SQLiteStorage.fetch_all` | دالة |
| `كوديجراف_مكب_ستوراج_سقليت_SQ_ليت_ستوراج_فيتش_واحد` | `codegraph_mcp.storage.sqlite.SQLiteStorage.fetch_one` | دالة |
| `كوديجراف_مكب_ستوراج_سقليت_SQ_ليت_ستوراج_كوميت` | `codegraph_mcp.storage.sqlite.SQLiteStorage.commit` | دالة |
| `كوديجراف_مكب_ستوراج_سقليت_SQ_ليت_ستوراج_كونيكتيون` | `codegraph_mcp.storage.sqlite.SQLiteStorage.connection` | دالة |
| `كوديجراف_مكب_ستوراج_سقليت_SQ_ليت_ستوراج_يكسيكوت` | `codegraph_mcp.storage.sqlite.SQLiteStorage.execute` | دالة |
| `كوديجراف_مكب_ستوراج_سقليت_SQ_ليت_ستوراج_يكسيكوت_كثير` | `codegraph_mcp.storage.sqlite.SQLiteStorage.execute_many` | دالة |
| `كوديجراف_مكب_ستوراج_سقليت_SQ_ليت_ستوراج_ينيتياليز` | `codegraph_mcp.storage.sqlite.SQLiteStorage.initialize` | دالة |
| `كوديجراف_مكب_ستوراج_فيكتورس_سيرتش_نتيجة` | `codegraph_mcp.storage.vectors.SearchResult` | دالة |
| `كوديجراف_مكب_ستوراج_فيكتورس_فيكتور_ستور` | `codegraph_mcp.storage.vectors.VectorStore` | دالة |
| `كوديجراف_مكب_ستوراج_فيكتورس_فيكتور_ستور_أضف` | `codegraph_mcp.storage.vectors.VectorStore.add` | دالة |
| `كوديجراف_مكب_ستوراج_فيكتورس_فيكتور_ستور_أضف_بيرسيستينت` | `codegraph_mcp.storage.vectors.VectorStore.add_persistent` | دالة |
| `كوديجراف_مكب_ستوراج_فيكتورس_فيكتور_ستور_احذف` | `codegraph_mcp.storage.vectors.VectorStore.remove` | دالة |
| `كوديجراف_مكب_ستوراج_فيكتورس_فيكتور_ستور_امسح` | `codegraph_mcp.storage.vectors.VectorStore.clear` | دالة |
| `كوديجراف_مكب_ستوراج_فيكتورس_فيكتور_ستور_جلب_إحصاءات` | `codegraph_mcp.storage.vectors.VectorStore.get_stats` | دالة |
| `كوديجراف_مكب_ستوراج_فيكتورس_فيكتور_ستور_سيرتش` | `codegraph_mcp.storage.vectors.VectorStore.search` | دالة |
| `كوديجراف_مكب_ستوراج_فيكتورس_فيكتور_ستور_سيرتش_حسب_ينتيتي` | `codegraph_mcp.storage.vectors.VectorStore.search_by_entity` | دالة |
| `كوديجراف_مكب_ستوراج_فيكتورس_فيكتور_ستور_ينيتياليز` | `codegraph_mcp.storage.vectors.VectorStore.initialize` | دالة |
| `كوديجراف_مكب_سيرفير_إنشاء_سيرفير` | `codegraph_mcp.server.create_server` | دالة |
| `كوديجراف_مكب_سيرفير_شغّل_سيرفير` | `codegraph_mcp.server.run_server` | دالة |
| `كوديجراف_مكب_سيرفير_شغّل_سيرفير_اسينك` | `codegraph_mcp.server.run_server_async` | دالة |
| `كوديجراف_مكب_كور_بارسير_AST_بارسير` | `codegraph_mcp.core.parser.ASTParser` | دالة |
| `كوديجراف_مكب_كور_بارسير_AST_بارسير_بارس_فيليس` | `codegraph_mcp.core.parser.ASTParser.parse_files` | دالة |
| `كوديجراف_مكب_كور_بارسير_AST_بارسير_بارس_ملف` | `codegraph_mcp.core.parser.ASTParser.parse_file` | دالة |
| `كوديجراف_مكب_كور_بارسير_AST_بارسير_ديتيكت_لانجواج` | `codegraph_mcp.core.parser.ASTParser.detect_language` | دالة |
| `كوديجراف_مكب_كور_بارسير_بارس_خطأ` | `codegraph_mcp.core.parser.ParseError` | دالة |
| `كوديجراف_مكب_كور_بارسير_بارس_نتيجة` | `codegraph_mcp.core.parser.ParseResult` | دالة |
| `كوديجراف_مكب_كور_بارسير_بارس_نتيجة_ميرج` | `codegraph_mcp.core.parser.ParseResult.merge` | دالة |
| `كوديجراف_مكب_كور_بارسير_ريلاتيون` | `codegraph_mcp.core.parser.Relation` | دالة |
| `كوديجراف_مكب_كور_بارسير_ريلاتيون_نوع` | `codegraph_mcp.core.parser.RelationType` | دالة |
| `كوديجراف_مكب_كور_بارسير_لوكاتيون` | `codegraph_mcp.core.parser.Location` | دالة |
| `كوديجراف_مكب_كور_بارسير_ينتيتي` | `codegraph_mcp.core.parser.Entity` | دالة |
| `كوديجراف_مكب_كور_بارسير_ينتيتي_نوع` | `codegraph_mcp.core.parser.EntityType` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_إحصاءات` | `codegraph_mcp.core.graph.GraphStatistics` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_كويري` | `codegraph_mcp.core.graph.GraphQuery` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين` | `codegraph_mcp.core.graph.GraphEngine` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_أضف_ريلاتيون` | `codegraph_mcp.core.graph.GraphEngine.add_relation` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_أضف_ريلاتيونس_باتش` | `codegraph_mcp.core.graph.GraphEngine.add_relations_batch` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_أضف_ينتيتي` | `codegraph_mcp.core.graph.GraphEngine.add_entity` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_أضف_ينتيتيس_باتش` | `codegraph_mcp.core.graph.GraphEngine.add_entities_batch` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_أغلق` | `codegraph_mcp.core.graph.GraphEngine.close` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_احذف_ملف_ينتيتيس` | `codegraph_mcp.core.graph.GraphEngine.delete_file_entities` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_امسح` | `codegraph_mcp.core.graph.GraphEngine.clear` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_جد_باثس` | `codegraph_mcp.core.graph.GraphEngine.find_paths` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_جد_ديبيندينسيس` | `codegraph_mcp.core.graph.GraphEngine.find_dependencies` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_جد_كاليرس` | `codegraph_mcp.core.graph.GraphEngine.find_callers` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_جد_كاليس` | `codegraph_mcp.core.graph.GraphEngine.find_callees` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_جلب_إحصاءات` | `codegraph_mcp.core.graph.GraphEngine.get_statistics` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_جلب_سوبجراف` | `codegraph_mcp.core.graph.GraphEngine.get_subgraph` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_جلب_نيغبورس` | `codegraph_mcp.core.graph.GraphEngine.get_neighbors` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_جلب_ينتيتي` | `codegraph_mcp.core.graph.GraphEngine.get_entity` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_ريسولف_ينتيتي_يد` | `codegraph_mcp.core.graph.GraphEngine.resolve_entity_id` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_سيرتش_حسب_اسم` | `codegraph_mcp.core.graph.GraphEngine.search_by_name` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_سيرتش_ينتيتيس` | `codegraph_mcp.core.graph.GraphEngine.search_entities` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_كويري` | `codegraph_mcp.core.graph.GraphEngine.query` | دالة |
| `كوديجراف_مكب_كور_جراف_جراف_ينجين_ينيتياليز` | `codegraph_mcp.core.graph.GraphEngine.initialize` | دالة |
| `كوديجراف_مكب_كور_جراف_كويري_نتيجة` | `codegraph_mcp.core.graph.QueryResult` | دالة |
| `كوديجراف_مكب_كور_جراف_كويري_نتيجة_إلى_قاموس` | `codegraph_mcp.core.graph.QueryResult.to_dict` | دالة |
| `كوديجراف_مكب_كور_جرافراج_جراف_RAG_سيرتش` | `codegraph_mcp.core.graphrag.GraphRAGSearch` | دالة |
| `كوديجراف_مكب_كور_جرافراج_جراف_RAG_سيرتش_جلوبال_سيرتش` | `codegraph_mcp.core.graphrag.GraphRAGSearch.global_search` | دالة |
| `كوديجراف_مكب_كور_جرافراج_جراف_RAG_سيرتش_لوكال_سيرتش` | `codegraph_mcp.core.graphrag.GraphRAGSearch.local_search` | دالة |
| `كوديجراف_مكب_كور_جرافراج_جلوبال_سيرتش_نتيجة` | `codegraph_mcp.core.graphrag.GlobalSearchResult` | دالة |
| `كوديجراف_مكب_كور_جرافراج_سيرتش_نتيجة` | `codegraph_mcp.core.graphrag.SearchResult` | دالة |
| `كوديجراف_مكب_كور_جرافراج_لوكال_سيرتش_نتيجة` | `codegraph_mcp.core.graphrag.LocalSearchResult` | دالة |
| `كوديجراف_مكب_كور_سيمانتيك_سيمانتيك_اناليزير` | `codegraph_mcp.core.semantic.SemanticAnalyzer` | دالة |
| `كوديجراف_مكب_كور_سيمانتيك_سيمانتيك_اناليزير_جينيرات_ديسكريبتيون` | `codegraph_mcp.core.semantic.SemanticAnalyzer.generate_description` | دالة |
| `كوديجراف_مكب_كور_سيمانتيك_سيمانتيك_اناليزير_جينيرات_كومونيتي_سوماري` | `codegraph_mcp.core.semantic.SemanticAnalyzer.generate_community_summary` | دالة |
| `كوديجراف_مكب_كور_سيمانتيك_سيمانتيك_اناليزير_جينيرات_يمبيدينج` | `codegraph_mcp.core.semantic.SemanticAnalyzer.generate_embedding` | دالة |
| `كوديجراف_مكب_كور_سيمانتيك_سيمانتيك_اناليزير_جينيرات_ينتيتي_يمبيدينج` | `codegraph_mcp.core.semantic.SemanticAnalyzer.generate_entity_embedding` | دالة |
| `كوديجراف_مكب_كور_سيمانتيك_سيمانتيك_ديسكريبتيون` | `codegraph_mcp.core.semantic.SemanticDescription` | دالة |
| `كوديجراف_مكب_كور_كومونيتي_كومونيتي` | `codegraph_mcp.core.community.Community` | دالة |
| `كوديجراف_مكب_كور_كومونيتي_كومونيتي_ديتيكتور` | `codegraph_mcp.core.community.CommunityDetector` | دالة |
| `كوديجراف_مكب_كور_كومونيتي_كومونيتي_ديتيكتور_حدّث_ينكريمينتال` | `codegraph_mcp.core.community.CommunityDetector.update_incremental` | دالة |
| `كوديجراف_مكب_كور_كومونيتي_كومونيتي_ديتيكتور_ديتيكت` | `codegraph_mcp.core.community.CommunityDetector.detect` | دالة |
| `كوديجراف_مكب_كور_كومونيتي_كومونيتي_نتيجة` | `codegraph_mcp.core.community.CommunityResult` | دالة |
| `كوديجراف_مكب_كور_لم_LLM_إعداد` | `codegraph_mcp.core.llm.LLMConfig` | دالة |
| `كوديجراف_مكب_كور_لم_LLM_إعداد_فروم_ينف` | `codegraph_mcp.core.llm.LLMConfig.from_env` | دالة |
| `كوديجراف_مكب_كور_لم_LLM_بروفيدير` | `codegraph_mcp.core.llm.LLMProvider` | دالة |
| `كوديجراف_مكب_كور_لم_LLM_بروفيدير_كومبليت` | `codegraph_mcp.core.llm.LLMProvider.complete` | دالة |
| `كوديجراف_مكب_كور_لم_LLM_بروفيدير_كومبليت_تدفق` | `codegraph_mcp.core.llm.LLMProvider.complete_stream` | دالة |
| `كوديجراف_مكب_كور_لم_LLM_ريسبونس` | `codegraph_mcp.core.llm.LLMResponse` | دالة |
| `كوديجراف_مكب_كور_لم_LLM_كلينت` | `codegraph_mcp.core.llm.LLMClient` | دالة |
| `كوديجراف_مكب_كور_لم_LLM_كلينت_انسوير_كود_كويستيون` | `codegraph_mcp.core.llm.LLMClient.answer_code_question` | دالة |
| `كوديجراف_مكب_كور_لم_LLM_كلينت_جينيرات_كوديباس_وفيرفيو` | `codegraph_mcp.core.llm.LLMClient.generate_codebase_overview` | دالة |
| `كوديجراف_مكب_كور_لم_LLM_كلينت_جينيرات_كومونيتي_سوماري` | `codegraph_mcp.core.llm.LLMClient.generate_community_summary` | دالة |
| `كوديجراف_مكب_كور_لم_LLM_كلينت_جينيرات_ينتيتي_ديسكريبتيون` | `codegraph_mcp.core.llm.LLMClient.generate_entity_description` | دالة |
| `كوديجراف_مكب_كور_لم_LLM_كلينت_كومبليت` | `codegraph_mcp.core.llm.LLMClient.complete` | دالة |
| `كوديجراف_مكب_كور_لم_افتح_AI_بروفيدير` | `codegraph_mcp.core.llm.OpenAIProvider` | دالة |
| `كوديجراف_مكب_كور_لم_افتح_AI_بروفيدير_كومبليت` | `codegraph_mcp.core.llm.OpenAIProvider.complete` | دالة |
| `كوديجراف_مكب_كور_لم_افتح_AI_بروفيدير_كومبليت_تدفق` | `codegraph_mcp.core.llm.OpenAIProvider.complete_stream` | دالة |
| `كوديجراف_مكب_كور_لم_انثروبيك_بروفيدير` | `codegraph_mcp.core.llm.AnthropicProvider` | دالة |
| `كوديجراف_مكب_كور_لم_انثروبيك_بروفيدير_كومبليت` | `codegraph_mcp.core.llm.AnthropicProvider.complete` | دالة |
| `كوديجراف_مكب_كور_لم_انثروبيك_بروفيدير_كومبليت_تدفق` | `codegraph_mcp.core.llm.AnthropicProvider.complete_stream` | دالة |
| `كوديجراف_مكب_كور_لم_رول_باسيد_بروفيدير` | `codegraph_mcp.core.llm.RuleBasedProvider` | دالة |
| `كوديجراف_مكب_كور_لم_رول_باسيد_بروفيدير_كومبليت` | `codegraph_mcp.core.llm.RuleBasedProvider.complete` | دالة |
| `كوديجراف_مكب_كور_لم_رول_باسيد_بروفيدير_كومبليت_تدفق` | `codegraph_mcp.core.llm.RuleBasedProvider.complete_stream` | دالة |
| `كوديجراف_مكب_كور_لم_لوكال_بروفيدير` | `codegraph_mcp.core.llm.LocalProvider` | دالة |
| `كوديجراف_مكب_كور_لم_لوكال_بروفيدير_كومبليت` | `codegraph_mcp.core.llm.LocalProvider.complete` | دالة |
| `كوديجراف_مكب_كور_لم_لوكال_بروفيدير_كومبليت_تدفق` | `codegraph_mcp.core.llm.LocalProvider.complete_stream` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_جلب_ماناجير` | `codegraph_mcp.core.engine_manager.get_manager` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_جلب_ينجين` | `codegraph_mcp.core.engine_manager.get_engine` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_شوتدون_كل` | `codegraph_mcp.core.engine_manager.shutdown_all` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_ينجين_ماناجير` | `codegraph_mcp.core.engine_manager.EngineManager` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_ينجين_ماناجير_أغلق` | `codegraph_mcp.core.engine_manager.EngineManager.close` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_ينجين_ماناجير_أغلق_كل` | `codegraph_mcp.core.engine_manager.EngineManager.close_all` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_ينجين_ماناجير_جلب_إحصاءات_مخزّن` | `codegraph_mcp.core.engine_manager.EngineManager.get_statistics_cached` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_ينجين_ماناجير_جلب_ينتيتي_مخزّن` | `codegraph_mcp.core.engine_manager.EngineManager.get_entity_cached` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_ينجين_ماناجير_جلب_ينجين` | `codegraph_mcp.core.engine_manager.EngineManager.get_engine` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_ينجين_ماناجير_جلب_ينستانك` | `codegraph_mcp.core.engine_manager.EngineManager.get_instance` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_ينجين_ماناجير_كويري_مخزّن` | `codegraph_mcp.core.engine_manager.EngineManager.query_cached` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_ينجين_ماناجير_هيلثتشيك` | `codegraph_mcp.core.engine_manager.EngineManager.healthcheck` | دالة |
| `كوديجراف_مكب_كور_ينجين_ماناجير_ينجين_ماناجير_ينفاليدات_ذاكرة_مؤقتة` | `codegraph_mcp.core.engine_manager.EngineManager.invalidate_cache` | دالة |
| `كوديجراف_مكب_كور_ينديكسير_فهرس_نتيجة` | `codegraph_mcp.core.indexer.IndexResult` | دالة |
| `كوديجراف_مكب_كور_ينديكسير_ملف_معلومات` | `codegraph_mcp.core.indexer.FileInfo` | دالة |
| `كوديجراف_مكب_كور_ينديكسير_ينديكسير` | `codegraph_mcp.core.indexer.Indexer` | دالة |
| `كوديجراف_مكب_كور_ينديكسير_ينديكسير_فهرس_ريبوسيتوري` | `codegraph_mcp.core.indexer.Indexer.index_repository` | دالة |
| `كوديجراف_مكب_كور_ينديكسير_ينديكسير_كومبوت_ملف_هاش` | `codegraph_mcp.core.indexer.Indexer.compute_file_hash` | دالة |
| `كوديجراف_مكب_لانجواجيس_إعداد_أساس_يكستراكتور` | `codegraph_mcp.languages.config.BaseExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_إعداد_أساس_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.config.BaseExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_إعداد_جلب_يكستراكتور` | `codegraph_mcp.languages.config.get_extractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_إعداد_ريجيستير_يكستراكتور` | `codegraph_mcp.languages.config.register_extractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_إعداد_لانجواج_إعداد` | `codegraph_mcp.languages.config.LanguageConfig` | دالة |
| `كوديجراف_مكب_لانجواجيس_بيثون_بيثون_يكستراكتور` | `codegraph_mcp.languages.python.PythonExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_بيثون_بيثون_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.python.PythonExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_تيبيسكريبت_نوع_سكريبت_يكستراكتور` | `codegraph_mcp.languages.typescript.TypeScriptExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_تيبيسكريبت_نوع_سكريبت_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.typescript.TypeScriptExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_جافا_جافا_يكستراكتور` | `codegraph_mcp.languages.java.JavaExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_جافا_جافا_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.java.JavaExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_جافاسكريبت_جافا_سكريبت_يكستراكتور` | `codegraph_mcp.languages.javascript.JavaScriptExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_جافاسكريبت_جافا_سكريبت_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.javascript.JavaScriptExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_جو_جو_يكستراكتور` | `codegraph_mcp.languages.go.GoExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_جو_جو_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.go.GoExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_روبي_روبي_يكستراكتور` | `codegraph_mcp.languages.ruby.RubyExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_روبي_روبي_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.ruby.RubyExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_روست_روست_يكستراكتور` | `codegraph_mcp.languages.rust.RustExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_روست_روست_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.rust.RustExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_سكالا_سكالا_يكستراكتور` | `codegraph_mcp.languages.scala.ScalaExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_سكالا_سكالا_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.scala.ScalaExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_سويفت_سويفت_يكستراكتور` | `codegraph_mcp.languages.swift.SwiftExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_سويفت_سويفت_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.swift.SwiftExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_فب_PHP_يكستراكتور` | `codegraph_mcp.languages.php.PHPExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_فب_PHP_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.php.PHPExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_كب_كب_يكستراكتور` | `codegraph_mcp.languages.cpp.CppExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_كب_كب_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.cpp.CppExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_كشارب_C_شارب_يكستراكتور` | `codegraph_mcp.languages.csharp.CSharpExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_كشارب_C_شارب_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.csharp.CSharpExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_كوتلين_كوتلين_يكستراكتور` | `codegraph_mcp.languages.kotlin.KotlinExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_كوتلين_كوتلين_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.kotlin.KotlinExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_لوا_لوا_يكستراكتور` | `codegraph_mcp.languages.lua.LuaExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_لوا_لوا_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.lua.LuaExtractor.extract` | دالة |
| `كوديجراف_مكب_لانجواجيس_هكل_HCL_يكستراكتور` | `codegraph_mcp.languages.hcl.HCLExtractor` | دالة |
| `كوديجراف_مكب_لانجواجيس_هكل_HCL_يكستراكتور_يكستراكت` | `codegraph_mcp.languages.hcl.HCLExtractor.extract` | دالة |
| `كوديجراف_مكب_مكب_برومبتس_ريجيستير` | `codegraph_mcp.mcp.prompts.register` | دالة |
| `كوديجراف_مكب_مكب_تولس_ريجيستير` | `codegraph_mcp.mcp.tools.register` | دالة |
| `كوديجراف_مكب_مكب_ريساورسيس_ريجيستير` | `codegraph_mcp.mcp.resources.register` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_بيرفورمانك_لوجير` | `codegraph_mcp.utils.logging.PerformanceLogger` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_بيرفورمانك_لوجير_ريبورت` | `codegraph_mcp.utils.logging.PerformanceLogger.report` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_بيرفورمانك_لوجير_مارك` | `codegraph_mcp.utils.logging.PerformanceLogger.mark` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_جلب_لوجير` | `codegraph_mcp.utils.logging.get_logger` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_ستروكتوريد_لوجير` | `codegraph_mcp.utils.logging.StructuredLogger` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_ستروكتوريد_لوجير_خطأ_ستروكت` | `codegraph_mcp.utils.logging.StructuredLogger.error_struct` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_ستروكتوريد_لوجير_ديبوج_ستروكت` | `codegraph_mcp.utils.logging.StructuredLogger.debug_struct` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_ستروكتوريد_لوجير_ستروكتوريد` | `codegraph_mcp.utils.logging.StructuredLogger.structured` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_ستروكتوريد_لوجير_معلومات_ستروكت` | `codegraph_mcp.utils.logging.StructuredLogger.info_struct` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_ستروكتوريد_لوجير_وارنينج_ستروكت` | `codegraph_mcp.utils.logging.StructuredLogger.warning_struct` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_سجل_كونتيكست` | `codegraph_mcp.utils.logging.LogContext` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_سيتوب_تسجيل` | `codegraph_mcp.utils.logging.setup_logging` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_كولوريد_فورماتير` | `codegraph_mcp.utils.logging.ColoredFormatter` | دالة |
| `كوديجراف_مكب_وتيلس_تسجيل_كولوريد_فورماتير_فورمات` | `codegraph_mcp.utils.logging.ColoredFormatter.format` | دالة |
| `كوديجراف_مكب_وتيلس_جيت_تشانج_نوع` | `codegraph_mcp.utils.git.ChangeType` | دالة |
| `كوديجراف_مكب_وتيلس_جيت_جيت_تشانج` | `codegraph_mcp.utils.git.GitChange` | دالة |
| `كوديجراف_مكب_وتيلس_جيت_جيت_وبيراتيونس` | `codegraph_mcp.utils.git.GitOperations` | دالة |
| `كوديجراف_مكب_وتيلس_جيت_جيت_وبيراتيونس_جلب_تراكيد_فيليس` | `codegraph_mcp.utils.git.GitOperations.get_tracked_files` | دالة |
| `كوديجراف_مكب_وتيلس_جيت_جيت_وبيراتيونس_جلب_تشانجيد_فيليس` | `codegraph_mcp.utils.git.GitOperations.get_changed_files` | دالة |
| `كوديجراف_مكب_وتيلس_جيت_جيت_وبيراتيونس_جلب_ريبو_روت` | `codegraph_mcp.utils.git.GitOperations.get_repo_root` | دالة |
| `كوديجراف_مكب_وتيلس_جيت_جيت_وبيراتيونس_جلب_كورينت_برانتش` | `codegraph_mcp.utils.git.GitOperations.get_current_branch` | دالة |
| `كوديجراف_مكب_وتيلس_جيت_جيت_وبيراتيونس_جلب_كوميت_هاش` | `codegraph_mcp.utils.git.GitOperations.get_commit_hash` | دالة |
| `كوديجراف_مكب_وتيلس_جيت_جيت_وبيراتيونس_جلب_ملف_كونتينت` | `codegraph_mcp.utils.git.GitOperations.get_file_content` | دالة |
| `كوديجراف_مكب_كور_بارسير_ريلاتيون_نوع_CALLS` | `codegraph_mcp.core.parser.RelationType.CALLS` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ريلاتيون_نوع_USES` | `codegraph_mcp.core.parser.RelationType.USES` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ريلاتيون_نوع_ديبيندس_ON` | `codegraph_mcp.core.parser.RelationType.DEPENDS_ON` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ريلاتيون_نوع_ريفيرينسيس` | `codegraph_mcp.core.parser.RelationType.REFERENCES` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ريلاتيون_نوع_يحتوي` | `codegraph_mcp.core.parser.RelationType.CONTAINS` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ريلاتيون_نوع_يمبليمينتس` | `codegraph_mcp.core.parser.RelationType.IMPLEMENTS` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ريلاتيون_نوع_يمبورتس` | `codegraph_mcp.core.parser.RelationType.IMPORTS` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ريلاتيون_نوع_ينهيريتس` | `codegraph_mcp.core.parser.RelationType.INHERITS` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ينتيتي_نوع_CLASS` | `codegraph_mcp.core.parser.EntityType.CLASS` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ينتيتي_نوع_ENUM` | `codegraph_mcp.core.parser.EntityType.ENUM` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ينتيتي_نوع_TRAIT` | `codegraph_mcp.core.parser.EntityType.TRAIT` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ينتيتي_نوع_TYPE_ALIAS` | `codegraph_mcp.core.parser.EntityType.TYPE_ALIAS` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ينتيتي_نوع_ستروكت` | `codegraph_mcp.core.parser.EntityType.STRUCT` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ينتيتي_نوع_فاريابل` | `codegraph_mcp.core.parser.EntityType.VARIABLE` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ينتيتي_نوع_فونكتيون` | `codegraph_mcp.core.parser.EntityType.FUNCTION` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ينتيتي_نوع_كونستانت` | `codegraph_mcp.core.parser.EntityType.CONSTANT` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ينتيتي_نوع_مودول` | `codegraph_mcp.core.parser.EntityType.MODULE` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ينتيتي_نوع_ميثود` | `codegraph_mcp.core.parser.EntityType.METHOD` | ثابت |
| `كوديجراف_مكب_كور_بارسير_ينتيتي_نوع_ينتيرفاك` | `codegraph_mcp.core.parser.EntityType.INTERFACE` | ثابت |
| `كوديجراف_مكب_كور_جرافراج_TYPE_تشيكينج` | `codegraph_mcp.core.graphrag.TYPE_CHECKING` | ثابت |
| `كوديجراف_مكب_كور_سيمانتيك_TYPE_تشيكينج` | `codegraph_mcp.core.semantic.TYPE_CHECKING` | ثابت |
| `كوديجراف_مكب_كور_لم_TYPE_تشيكينج` | `codegraph_mcp.core.llm.TYPE_CHECKING` | ثابت |
| `كوديجراف_مكب_وتيلس_تسجيل_DEBUG_فورمات` | `codegraph_mcp.utils.logging.DEBUG_FORMAT` | ثابت |
| `كوديجراف_مكب_وتيلس_تسجيل_افتراضي_فورمات` | `codegraph_mcp.utils.logging.DEFAULT_FORMAT` | ثابت |
| `كوديجراف_مكب_وتيلس_تسجيل_كولوريد_فورماتير_RESET` | `codegraph_mcp.utils.logging.ColoredFormatter.RESET` | ثابت |
