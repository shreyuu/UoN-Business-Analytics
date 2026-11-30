# Graph Report - UoN-Business-Analytics  (2026-11-30)

## Corpus Check
- 209 files · ~461,049 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 1142 nodes · 1828 edges · 81 communities (67 shown, 14 thin omitted)
- Extraction: 75% EXTRACTED · 25% INFERRED · 0% AMBIGUOUS · INFERRED: 459 edges (avg confidence: 0.85)
- Token cost: 3,238,116 input · 0 output

## Graph Freshness
- Built from commit: `8d0576e9`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Databricks Test Fixtures
- Databricks Bundle Code
- Cluster Rendering Helpers
- Julia Fractal Script
- Sample Trips ETL
- Sample Zones ETL
- Notion Sync Dependencies
- Notion Plan Sync Script
- BUSI4373 Package Config
- Group Project Reflection (BUSI4372)
- Bluesky Brand Analytics (CW2)
- Data at Scale Foundations
- ML Weeks 2-4: Prep and Metrics
- Final Submission Notebooks and Audit
- Neural Nets and Foundation Models
- Wired vs Verge Topics
- ML Exam Checklists and Pitfalls
- MRP Seminar Exercises
- RQ2: Lead Time and Degradation
- Dissertation Project Plan
- Customer Segmentation (CW1)
- Boolean Harness Results
- JIT, Lean, TOC, Postponement
- Data Visualisation and Tableau
- Limitations, Future Work and Shadow Model
- Bluesky Engagement and Sentiment
- Dissertation CI and Reproducibility
- Forecasting and Inventory Lectures
- Drift Types and Research Problem
- FBA Subscription Classifier
- ML Workflow and Overfitting
- RQ3: Detectors and Negative Controls
- Repository Guidance Docs
- Vote Dominance and Calibration
- Solar PV Supply Chain Flowchart
- Collaborative SC Planning
- Forecasting Methods and Errors
- Churn Report and Pipeline (BUSI4373)
- Lecture 2: Forecasting and Capacity
- MRP Lot Sizing Methods
- Observability Proposition and Contributions
- S4 Reliance Structure and MCR
- MRP and MPS Sample Questions
- TF-IDF and Vector Space Model
- Aggregate Planning Strategies
- ML Weeks 5-8: Temporal and Importance
- Research Gap and Prior Work
- Dissertation Chapters and Conclusions
- Starbucks Pitch Presentation
- Aggregate Planning Cases
- SHAP Signals and Null Bands
- Churn Model Design (BUSI4373)
- K-Means Selection Plots
- Bagging vs Boosting
- Relational Databases and SQL
- Blockchain in Supply Chains
- MRP Process and Assumptions
- Chase Strategy Q&A
- N/LAB Logo Image
- Supply Chain Fundamentals
- Examiner Expectations
- Exam Time Management
- Lecture 3: MRP and ERP
- Aggregate Planning Worksheet
- Aggregate Planning Solutions
- Seminar Four Slides
- MRP Worksheet Solutions
- MRP Worksheet
- Seminar Five File Node
- Normal Distribution Table
- Evolution of Operations Planning
- ML Exam Notes: Causality and Importance

## God Nodes (most connected - your core abstractions)
1. `Final Dissertation: Identifying feature drift using variable importance and MCR` - 57 edges
2. `Refitted SHAP importance departure signal` - 34 edges
3. `Rotating hyperplane benchmark (200,000 x 10)` - 28 edges
4. `Frozen-model SHAP signal` - 27 edges
5. `Random Forest ensemble vote dominance` - 24 edges
6. `Boolean validation harness with exact ground truth` - 22 edges
7. `DDM drift detector` - 21 edges
8. `ADWIN drift detector` - 19 edges
9. `Bootstrap null-band and persistence alarm rule` - 19 edges
10. `Lead time before performance degradation` - 17 edges

## Surprising Connections (you probably didn't know these)
- `Model Class Reliance (MCR)` --semantically_similar_to--> `Model Class Reliance (MCR)`  [INFERRED] [semantically similar]
  Dissertation/docs/latest_draft/files/final submission/[student-id]_BUSI4374_2526.pdf → Machine-Learning-and-Predictive-Analytics/Claude_ML_Cram_Sheet.md
- `LDA topic modelling (Gensim, pyLDAvis)` --semantically_similar_to--> `LDA topic modelling`  [INFERRED] [semantically similar]
  Analytics-Specializations-and-Applications/BUSI4370_CW2/brief-material/Week_7_Text_Analytics_case_study_with_solutions.pdf → Analytics-Specializations-and-Applications/BUSI4370_CW2/README.md
- `Transactional data as receipt` --semantically_similar_to--> `Shop receipt format (till, loyalty ID, description, qty, amount)`  [INFERRED] [semantically similar]
  D@S/sql-test-2/section-A/D@S Session 2.pdf → D@S/shopping_data_small/2007/04/01/2007-04-01_customer-A.txt
- `Support vector machines` --semantically_similar_to--> `Support vector machines`  [INFERRED] [semantically similar]
  Machine-Learning-and-Predictive-Analytics/Claude_ML_Exam_Notes.md → Machine-Learning-and-Predictive-Analytics/ML_NOTES/week 3.pdf
- `Procedural Overfitting` --semantically_similar_to--> `Procedural overfitting`  [INFERRED] [semantically similar]
  Machine-Learning-and-Predictive-Analytics/Claude_ML_Cram_Sheet.md → Machine-Learning-and-Predictive-Analytics/ML_NOTES/week 4.pdf

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Forecasting methods matched to time-series pattern** — supply_chain_planning_and_management_lectures_l4_sc_planning_methods_techniques_time_series_forecasting_busi4496_forecasting_25_26_moodle_moving_average, supply_chain_planning_and_management_lectures_l4_sc_planning_methods_techniques_time_series_forecasting_busi4496_forecasting_25_26_moodle_exponential_smoothing, supply_chain_planning_and_management_lectures_l4_sc_planning_methods_techniques_time_series_forecasting_busi4496_forecasting_25_26_moodle_holt_method, supply_chain_planning_and_management_lectures_l4_sc_planning_methods_techniques_time_series_forecasting_busi4496_forecasting_25_26_moodle_holt_winters, supply_chain_planning_and_management_lectures_l4_sc_planning_methods_techniques_time_series_forecasting_busi4496_forecasting_25_26_moodle_trend_regression [EXTRACTED 0.90]
- **Forecasting methods compared in tutorials** — supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_forecasting_busi4496_solutions_forecasting_moving_average, supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_forecasting_busi4496_solutions_forecasting_exponential_smoothing, supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_forecasting_busi4496_solutions_forecasting_holt_double_exponential_smoothing, supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_forecasting_busi4496_solutions_forecasting_regression_forecast, supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_forecasting_busi4496_solutions_forecasting_forecast_error_measures [EXTRACTED 0.90]
- **Production planning hierarchy: aggregate plan, MPS, MRP** — supply_chain_planning_and_management_lectures_l3_supply_chain_planning_processes_and_systems_2_sample_questions_l3_aggregate_planning, supply_chain_planning_and_management_lectures_l3_supply_chain_planning_processes_and_systems_2_sample_questions_l3_master_production_schedule, supply_chain_planning_and_management_lectures_l3_supply_chain_planning_processes_and_systems_2_sample_questions_l3_mrp [EXTRACTED 0.90]
- **AI coding assistant guidance files** — claude_claude_md, agents_agents_md, gemini_gemini_md [EXTRACTED 0.95]
- **Databricks bundle resources** — machine_learning_and_predictive_analytics_busi4373_cw_databricks_readme_busi4373_cw_bundle_readme, machine_learning_and_predictive_analytics_busi4373_cw_databricks_resources_busi4373_cw_etl_pipeline_busi4373_cw_etl_pipeline, machine_learning_and_predictive_analytics_busi4373_cw_databricks_resources_sample_job_job_sample_job, machine_learning_and_predictive_analytics_busi4373_cw_databricks_src_busi4373_cw_etl_readme_etl_pipeline_source_readme [EXTRACTED 0.95]
- **Dissertation drift signals compared against baselines** — readme_shap_importance_signal, readme_vote_dominance_signal, readme_ddm_adwin_baselines, readme_bootstrap_alarm_bands [EXTRACTED 0.95]
- **TOC applied to BEST COLOUR via DBR** — supply_chain_planning_and_management_lectures_l9_sc_planning_methods_and_techniques_demand_driven_techniques_busi4496_lecture_9_kaban_jit_lean_postp_2025_class_toc, supply_chain_planning_and_management_lectures_l9_sc_planning_methods_and_techniques_demand_driven_techniques_sample_questions_l9_five_focusing_steps, supply_chain_planning_and_management_lectures_l9_sc_planning_methods_and_techniques_demand_driven_techniques_sample_questions_l9_drum_buffer_rope, supply_chain_planning_and_management_lectures_l9_sc_planning_methods_and_techniques_demand_driven_techniques_sample_questions_l9_best_colour_case [EXTRACTED 0.95]
- **Capacity-constrained lot-shifting procedure** — supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_mrp_seminar_slides_cumulative_feasibility_test, supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_mrp_seminar_slides_backshifting, supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_mrp_seminar_slides_improvement_procedure, supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_mrp_seminar_slides_total_cost_formula [EXTRACTED 1.00]
- **CW1 segmentation pipeline** — analytics_specializations_and_applications_busi4370_cw1_final_asa_busi4370_studentid_asa_busi4370_studentid_winsorisation, analytics_specializations_and_applications_busi4370_cw1_final_asa_busi4370_studentid_asa_busi4370_studentid_robustscaler, analytics_specializations_and_applications_busi4370_cw1_final_asa_busi4370_studentid_asa_busi4370_studentid_pca_six_components_81pct, analytics_specializations_and_applications_busi4370_cw1_final_asa_busi4370_studentid_asa_busi4370_studentid_kmeans_five_clusters, analytics_specializations_and_applications_busi4370_cw1_final_asa_busi4370_studentid_asa_busi4370_studentid_adjusted_rand_index_stability [EXTRACTED 1.00]
- **CW2 seven-notebook analytics pipeline** — analytics_specializations_and_applications_busi4370_cw2_readme_notebook_01, analytics_specializations_and_applications_busi4370_cw2_readme_notebook_02, analytics_specializations_and_applications_busi4370_cw2_readme_notebook_03, analytics_specializations_and_applications_busi4370_cw2_readme_notebook_04, analytics_specializations_and_applications_busi4370_cw2_readme_notebook_05, analytics_specializations_and_applications_busi4370_cw2_readme_notebook_06, analytics_specializations_and_applications_busi4370_cw2_readme_notebook_07 [EXTRACTED 1.00]
- **CW2 marking criteria** — analytics_specializations_and_applications_busi4370_cw2_brief_material_busi4370_2025_26_cw2_marksheet_practical, analytics_specializations_and_applications_busi4370_cw2_brief_material_busi4370_2025_26_cw2_marksheet_exec, analytics_specializations_and_applications_busi4370_cw2_brief_material_busi4370_2025_26_cw2_marksheet_method, analytics_specializations_and_applications_busi4370_cw2_brief_material_busi4370_2025_26_cw2_marksheet_data, analytics_specializations_and_applications_busi4370_cw2_brief_material_busi4370_2025_26_cw2_marksheet_brand, analytics_specializations_and_applications_busi4370_cw2_brief_material_busi4370_2025_26_cw2_marksheet_micro, analytics_specializations_and_applications_busi4370_cw2_brief_material_busi4370_2025_26_cw2_marksheet_concl, analytics_specializations_and_applications_busi4370_cw2_brief_material_busi4370_2025_26_cw2_marksheet_func, analytics_specializations_and_applications_busi4370_cw2_brief_material_busi4370_2025_26_cw2_marksheet_clarity, analytics_specializations_and_applications_busi4370_cw2_brief_material_busi4370_2025_26_cw2_marksheet_pres [EXTRACTED 1.00]
- **Sample shopping receipt dataset** — d_s_shopping_data_small_2007_04_01_2007_04_01_customer_a, d_s_shopping_data_small_2007_04_01_2007_04_01_customer_b, d_s_shopping_data_small_2007_04_02_2007_04_02_customer_b, d_s_shopping_data_small_2007_04_02_2007_04_02_customer_c, d_s_shopping_data_small_2007_04_03_2007_04_03_customer_a, d_s_shopping_data_small_2007_04_03_2007_04_03_customer_b [EXTRACTED 1.00]
- **Weather API to SQL table pipeline** — d_s_d_s_prac_9_data_cleaning_web_apis_databricks_web_api, d_s_d_s_prac_9_data_cleaning_web_apis_databricks_weather_table, d_s_d_s_prac_9_data_cleaning_web_apis_databricks_parameterised_sql, d_s_d_s_prac_9_data_cleaning_web_apis_databricks_footfall_model [EXTRACTED 1.00]
- **FoodCorp churn modelling pipeline** — machine_learning_and_predictive_analytics_busi4373_cw_busi4373_studentid_2526_churn_definition_beta_49, machine_learning_and_predictive_analytics_busi4373_cw_busi4373_studentid_2526_feature_engineering_30_predictors, machine_learning_and_predictive_analytics_busi4373_cw_busi4373_studentid_2526_temporal_holdout_r300_400_500, machine_learning_and_predictive_analytics_busi4373_cw_busi4373_studentid_2526_candidate_models, machine_learning_and_predictive_analytics_busi4373_cw_busi4373_studentid_2526_tuned_random_forest, machine_learning_and_predictive_analytics_busi4373_cw_busi4373_studentid_2526_threshold_analysis [EXTRACTED 1.00]
- **Candidate importance-based drift signals vs error baselines** — dissertation_docs_latest_draft_files_final_submission_studentid_busi4374_2526_refitted_shap_signal, dissertation_docs_latest_draft_files_final_submission_studentid_busi4374_2526_frozen_shap_signal, dissertation_docs_latest_draft_files_final_submission_studentid_busi4374_2526_vote_dominance, dissertation_docs_latest_draft_files_final_submission_studentid_busi4374_2526_ddm, dissertation_docs_latest_draft_files_final_submission_studentid_busi4374_2526_adwin [EXTRACTED 1.00]
- **Neural network training loop** — machine_learning_and_predictive_analytics_ml_notes_week_9_cost_function, machine_learning_and_predictive_analytics_ml_notes_week_9_gradient_descent, machine_learning_and_predictive_analytics_ml_notes_week_9_backpropagation, machine_learning_and_predictive_analytics_ml_notes_week_9_batch_stochastic_and_mini_batch_gradient_descent [EXTRACTED 1.00]
- **SQL date and time functions** — d_s_sql_test_2_section_b_d_s_session_9_date_trunc, d_s_sql_test_2_section_b_d_s_session_9_extract_function, d_s_sql_test_2_section_b_d_s_session_9_date_add [EXTRACTED 1.00]
- **Two-arm design: hyperplane benchmark plus Boolean harness with null-band evaluation** — dissertation_docs_latest_draft_files_final_submission_studentid_busi4374_2526_rotating_hyperplane, dissertation_docs_latest_draft_files_final_submission_studentid_busi4374_2526_boolean_validation_harness, dissertation_docs_latest_draft_files_final_submission_studentid_busi4374_2526_null_band_rule, dissertation_docs_latest_draft_files_final_submission_studentid_busi4374_2526_permutation_negative_control [EXTRACTED 1.00]
- **Orange workflow translated to pandas/sklearn** — machine_learning_and_predictive_analytics_ml_notes_week_1_read_csv_loading, machine_learning_and_predictive_analytics_ml_notes_week_1_select_x_y, machine_learning_and_predictive_analytics_ml_notes_week_1_sklearn_model_objects, machine_learning_and_predictive_analytics_ml_notes_week_1_cross_val_score [EXTRACTED 1.00]
- **Supply chain collaboration mechanisms (VMI, CPFR, partnerships)** — supply_chain_planning_and_management_lectures_l10_collaborative_planning_and_control_across_the_supply_chain_busi4496_lecture_10_self_study_2024_vendor_managed_inventory, supply_chain_planning_and_management_lectures_l10_collaborative_planning_and_control_across_the_supply_chain_busi4496_lecture_10_planning_control_across_the_sc_2025_cpfr, supply_chain_planning_and_management_lectures_l1_introduction_and_overview_sample_questions_l10_partnerships_for_collaboration, supply_chain_planning_and_management_lectures_l10_collaborative_planning_and_control_across_the_supply_chain_busi4496_lecture_10_planning_control_across_the_sc_2025_bullwhip_effect [INFERRED 0.75]
- **Feature importance/selection techniques** — machine_learning_and_predictive_analytics_claude_ml_cram_sheet_univariate_vim, machine_learning_and_predictive_analytics_claude_ml_cram_sheet_permutation_importance, machine_learning_and_predictive_analytics_claude_ml_cram_sheet_rfe, machine_learning_and_predictive_analytics_claude_ml_cram_sheet_boruta, machine_learning_and_predictive_analytics_claude_ml_cram_sheet_mcr, machine_learning_and_predictive_analytics_claude_ml_cram_sheet_shap_ice_pdp [INFERRED 0.75]
- **Engagement distribution descriptive figures** — analytics_specializations_and_applications_busi4370_cw2_outputs_figures_03_engagement_distribution_log, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_04_zero_engagement_share, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_05_engagement_composition, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_07_engagement_by_post_length [INFERRED 0.75]
- **Posting timing figures** — analytics_specializations_and_applications_busi4370_cw2_outputs_figures_02_weekly_volume, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_03b_posting_hour_distribution, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_03c_posting_weekday_heatmap [INFERRED 0.75]
- **Sentiment figures** — analytics_specializations_and_applications_busi4370_cw2_outputs_figures_08_sentiment_distribution, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_09_15day_sentiment, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_06b_engagement_logit_forest [INFERRED 0.75]
- **Leak-free model selection workflow** — machine_learning_and_predictive_analytics_ml_notes_week_4_procedural_overfitting, machine_learning_and_predictive_analytics_ml_notes_week_4_nested_cross_validation, machine_learning_and_predictive_analytics_ml_notes_week_4_gridsearchcv, machine_learning_and_predictive_analytics_ml_notes_week_2_sklearn_pipelines [INFERRED 0.75]
- **Digital enablers across solar supply chain map** — supply_chain_planning_and_management_flowchart_2_digital_technologies_planning_systems, supply_chain_planning_and_management_lectures_l3_supply_chain_planning_processes_and_systems_2_3_busi4496_lecture_3_self_study_2_erp_2_erp_systems, supply_chain_planning_and_management_lectures_l10_collaborative_planning_and_control_across_the_supply_chain_busi4496_lecture_10_planning_control_across_the_sc_2025_blockchain_solutions, supply_chain_planning_and_management_lectures_l3_supply_chain_planning_processes_and_systems_2_3_busi4496_lecture_3_self_study_1_mrp_mrp [INFERRED 0.75]
- **Demand-driven techniques: Kanban, JIT, Lean, TOC** — supply_chain_planning_and_management_lectures_l9_sc_planning_methods_and_techniques_demand_driven_techniques_busi4496_lecture_9_kaban_jit_lean_postp_2023_online_kanban, supply_chain_planning_and_management_lectures_l9_sc_planning_methods_and_techniques_demand_driven_techniques_busi4496_lecture_9_kaban_jit_lean_postp_2023_online_jit, supply_chain_planning_and_management_lectures_l9_sc_planning_methods_and_techniques_demand_driven_techniques_busi4496_lecture_9_kaban_jit_lean_postp_2023_online_lean, supply_chain_planning_and_management_lectures_l9_sc_planning_methods_and_techniques_demand_driven_techniques_busi4496_lecture_9_kaban_jit_lean_postp_2023_online_theory_of_constraints [INFERRED 0.85]
- **Chapter 4 detector comparison: signals, accuracy, alarm timing and positions** — dissertation_figures_fig4_2_signals, dissertation_figures_fig4_3_accuracy_full_trajectory, dissertation_figures_fig4_5_alarm_timing_and_lead, dissertation_figures_fig4_6_detector_alarm_positions [INFERRED 0.85]
- **D@S visualisation teaching sequence** — d_s_sql_test_2_section_a_d_s_session_2_visualisations, d_s_sql_test_2_section_a_d_s_session_3, d_s_sql_test_2_section_a_d_s_session_4 [INFERRED 0.85]
- **Deterministic and stochastic inventory control models** — supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_formulasheet_n14c47_new_eoq, supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_formulasheet_n14c47_new_poq, supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_formulasheet_n14c47_new_quantity_discount, supply_chain_planning_and_management_lectures_tutorial_problems_and_solutions_formulasheet_n14c47_new_rq_model [INFERRED 0.85]
- **ML exam revision note set** — machine_learning_and_predictive_analytics_claude_ml_cram_sheet_ml_cram_sheet, machine_learning_and_predictive_analytics_claude_ml_exam_notes_ml_exam_notes, machine_learning_and_predictive_analytics_ml_exam_revision_notes_ml_last_night_revision_notes [INFERRED 0.85]
- **Frozen vs refitted model comparison figures** — dissertation_scripts_fig3_1_swing, dissertation_scripts_fig3_2_inversion, dissertation_scripts_fig3_3_accuracy, dissertation_scripts_fig3_7_signals [INFERRED 0.85]
- **Frozen vs refitted model comparison figures** — dissertation_figures_fig3_2_swing, dissertation_figures_fig3_3_inversion, dissertation_figures_fig3_7_accuracy, dissertation_figures_fig3_13_nullband [INFERRED 0.85]
- **Planning topics in the hierarchical planning model** — supply_chain_planning_and_management_lectures_l2_supply_chain_planning_processes_and_systems_1_2_busi4496_lecture_2_forecasting_inv_capac_2025_hierarchical_planning_model, supply_chain_planning_and_management_lectures_l3_supply_chain_planning_processes_and_systems_2_3_busi4496_lecture_3_aggsop_mrp_erp_final_2025_final_aggregate_planning, supply_chain_planning_and_management_lectures_l3_supply_chain_planning_processes_and_systems_2_3_busi4496_lecture_3_aggsop_mrp_erp_final_2025_final_sales_and_operations_planning, supply_chain_planning_and_management_lectures_l3_supply_chain_planning_processes_and_systems_2_3_busi4496_lecture_3_self_study_1_mrp_mrp_ii [INFERRED 0.85]
- **K selection diagnostics for customer segmentation** — analytics_specializations_and_applications_busi4370_cw1_elbow_plot_elbow_method, analytics_specializations_and_applications_busi4370_cw1_silhouette_plot_silhouette_score, analytics_specializations_and_applications_busi4370_cw1_elbow_plot_kmeans_inertia [INFERRED 0.85]
- **Micro-influencer candidate selection** — analytics_specializations_and_applications_busi4370_cw2_outputs_figures_16_perceptual_map_perceptual_map_axes, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_16_verge_micro_candidates_top_micro_influencers, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_16_wired_micro_candidates_top_micro_influencers, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_16_perceptual_map_bluesky_user_8 [INFERRED 0.85]
- **Model interpretation toolkit** — machine_learning_and_predictive_analytics_ml_notes_week_7_partial_dependence_plots, machine_learning_and_predictive_analytics_ml_notes_week_7_shap_values, machine_learning_and_predictive_analytics_ml_notes_week_6_permutation_importance, machine_learning_and_predictive_analytics_ml_notes_week_7_ice_plots [INFERRED 0.85]
- **Null band and reference calibration figures** — dissertation_figures_fig3_11_null_band_bootstrap, dissertation_figures_fig3_12_dominance_calibration, dissertation_figures_fig3_13_nullband [INFERRED 0.85]
- **Relational design foundations** — d_s_sql_test_2_section_b_d_s_session_6_normalization, d_s_sql_test_2_section_b_d_s_session_6_primary_and_foreign_keys, d_s_sql_test_2_section_b_d_s_session_6_data_redundancy, d_s_sql_test_2_section_b_d_s_session_6_update_insert_delete_anomalies [INFERRED 0.85]
- **Submission reproducibility package** — dissertation_final_submission_studentid_busi4374_2526_readme_main_notebook, dissertation_final_submission_studentid_busi4374_2526_readme_xor_notebook, dissertation_final_submission_studentid_busi4374_2526_readme_driftdatasets_zip, dissertation_requirements, dissertation_final_submission_final_submission_audit_numerical_verification [INFERRED 0.85]
- **TF-IDF weighting in vector space retrieval** — analytics_specializations_and_applications_other_tf_term_frequency_weighting, analytics_specializations_and_applications_other_idf_inverse_document_frequency, analytics_specializations_and_applications_other_vsm_vector_space_retrieval [INFERRED 0.85]
- **Topic modelling and keyword analysis pipeline figures** — analytics_specializations_and_applications_busi4370_cw2_outputs_figures_11_top_keywords_brand_stripped_keywords, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_12_lda_coherence_lda_coherence_by_k, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_13_wired_topic_wordclouds_wired_topics, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_14_verge_topic_wordclouds_verge_topics, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_15_verge_keyword_network_verge_cooccurrence_network, analytics_specializations_and_applications_busi4370_cw2_outputs_figures_15_wired_keyword_network_wired_cooccurrence_network [INFERRED 0.85]

## Communities (81 total, 14 thin omitted)

### Community 19 - "Databricks Test Fixtures"
Cohesion: 0.18
Nodes (14): _allow_stderr_output(), _enable_fallback_compute(), load_fixture(), pytest_configure(), spark(), Config, fixture, SparkSession (+6 more)

### Community 39 - "Databricks Bundle Code"
Cohesion: 0.29
Nodes (3): main(), find_all_taxis(), DataFrame

### Community 42 - "Cluster Rendering Helpers"
Cohesion: 0.29
Nodes (6): channel_results(), cluster_results(), pca_results(), Visualizes the PCA-reduced cluster data in two dimensions Adds cues for cluster…, Visualizes the PCA-reduced cluster data in two dimensions using the full…, Create a DataFrame of the PCA results Includes dimension feature weights and…

### Community 45 - "Julia Fractal Script"
Cohesion: 0.29
Nodes (6): display_results(), generate_julia_fractal(), print_full_matrix(), Display the fractal image, matrix, and statistics, Print the full numerical matrix to console, Generate Julia set fractal with three iteration levels using cumulative golden…

### Community 15 - "Notion Sync Dependencies"
Cohesion: 0.10
Nodes (20): author, dependencies, dotenv, notion-to-md, @notionhq/client, description, directories, doc (+12 more)

### Community 60 - "Notion Plan Sync Script"
Cohesion: 0.50
Nodes (3): mdString, n2m, notion

### Community 46 - "Group Project Reflection (BUSI4372)"
Cohesion: 0.29
Nodes (7): BUSI4372 individual reflective report (Data Engineer role), Gibbs (1988) reflective cycle, Tuckman (1965) group development model, Collaborative Working Agreement (CWA), Starbucks one-size-fits-all loyalty problem, VASP-N Consultancy meeting record (28 Jan - 3 May 2026), Company selection criteria (incl. 17-week deliverability)

### Community 0 - "Bluesky Brand Analytics (CW2)"
Cohesion: 0.05
Nodes (53): 01 Data collection, 02 Data cleaning, 03 Exploratory analysis, 04 Sentiment, 05 Topics and keywords, 06 Network and influencer, 07 Perceptual map, Degree centrality (+45 more)

### Community 1 - "Data at Scale Foundations"
Cohesion: 0.06
Nodes (48): Data cleaning (shops table quality checks), Footfall prediction model (daily basket count, Nottingham store), HTTP status codes (200, 400, 403), Missing data checks, One-to-many relationship and inner join, shops table, Inconsistent store codes from merged systems, weather table (date, min_temp, max_temp, rain, cloud_cover) (+40 more)

### Community 10 - "ML Weeks 2-4: Prep and Metrics"
Cohesion: 0.08
Nodes (33): Support Vector Machines, SVM C, Kernel and gamma, SVM Needs Scaling, Exam structure and revision, Deletion of missing data, Feature scaling, Imputation, kNN regression (+25 more)

### Community 11 - "Final Submission Notebooks and Audit"
Cohesion: 0.20
Nodes (14): Python 3.12.12 environment, river==0.25.0, scikit-learn==1.9.0, shap==0.52.0, Python 3.12.12 environment (Python 3.14 avoided); harness seed 42; permutation seeds 0, 1, 2 and 0, Notebook verification cells assert canonical values; execution halts if any assertion fails, Canonical numerical verification of notebooks, XOR notebook execution counts start at 24 (+6 more)

### Community 12 - "Neural Nets and Foundation Models"
Cohesion: 0.07
Nodes (37): CNN, LSTM and Transformers, Exploding Gradients Signs, Foundation Models, Neural Networks, NN Weight Initialisation, NN Output Layer and Loss Choice, Vanishing Gradients Fixes, AdaGrad and Adam (+29 more)

### Community 13 - "Wired vs Verge Topics"
Cohesion: 0.11
Nodes (23): Negative posts get highest mean likes/reposts (Wired ~45 likes); medians near 0 (heavy skew), Top brand-stripped keywords (Wired: magazine, report, trump, doge; Verge: article, report, google), LDA c_v coherence by k=4..8 (Verge peaks k=6, Wired peaks k=8/4), Wired topics: DOGE/surveillance, war/data/AI, generated content, OpenAI/Anthropic/Musk, Trump/code, Verge topics: social/Trump, Musk/Meta/Xbox, Apple/Xbox/Google products, model/version/game, Google/phone/search, Verge keyword network: sparse, Xbox/Microsoft/OpenAI/Musk hub, Wired keyword network: dense political-tech core (trump, doge, musk, government, data), Perceptual map axes: politics-power vs consumer tech, critical vs enthusiastic (+15 more)

### Community 14 - "ML Exam Checklists and Pitfalls"
Cohesion: 0.05
Nodes (48): NN Code Bugs (batch norm, validation_data), Categorical Encoding Choices, Data Leakage (split before scaling), Global RF with Lags vs Per-customer ARIMA, List-kNN vs Tree-kNN Complexity, Missingness MCAR/MAR/MNAR, Model Comparison and Preprocessing, Money Sentences for Marks (+40 more)

### Community 16 - "MRP Seminar Exercises"
Cohesion: 0.16
Nodes (20): Alt Scenario Plan Costs (1212.50 vs 1062.50), Lot Shifting / Backshifting, Product Y BOM (X x2, U, V, W, T), Cumulative Capacity vs Demand Feasibility Test, EOQ Lot Sizing, Total Gross Requirements for X (2X from Y + 1X from U), Improvement Procedure (holding < setup cost), Lead-Time Offsetting of Orders (+12 more)

### Community 17 - "RQ2: Lead Time and Degradation"
Cohesion: 0.13
Nodes (23): RQ2, Degradation point: accuracy more than 0.02 below reference for three consecutive windows; lead = degradation minus alarm, Detection delay: windows from reference event to first alarm, reported on the harness only, False-alarm behaviour: harness null band; benchmark permuted copies as negative control, not a rate, Evaluation measures: detection delay (harness), false-alarm behaviour, lead time, Lead time before performance degradation, Objective: evaluate alarm timing, permutation negative control and lead time against calibrated null bands, Alarm at first window whose departure exceeds the band and stays above for three consecutive windows (+15 more)

### Community 18 - "Dissertation Project Plan"
Cohesion: 0.12
Nodes (19): Claude (Anthropic) as AI tool, Claim: every reference independently verified by student, vlosing/driftDatasets benchmark collection, Future work: real operational data with mixed and unscheduled drift, Limitation: two synthetic sources, so external validity to operational data is not established, Declaration of LLM assistance: ChatGPT and Claude used; no numerical results generated by an LLM, Objective: implement a windowed pipeline of importance, vote-dominance and reliance signals plus baselines, Phase 0 feasibility spike (+11 more)

### Community 2 - "Customer Segmentation (CW1)"
Cohesion: 0.08
Nodes (39): main.py earlier pipeline script (k=6), Pen profiles and statistical summary per segment (5-7 segments), Three deliverables: report, Jupyter notebook, segment CSV, 3,000 word limit, deadline 3pm 5 March 2026, Adjusted Rand Index stability check, Cashpoint Users, Core Grocery Shoppers, Drinks and Tobacco Customers (+31 more)

### Community 20 - "Boolean Harness Results"
Cohesion: 0.17
Nodes (16): Boolean validation harness with exact ground truth, Label column never modified; nominal 10% mutation per step is about 5% effective, Cumulative without-replacement mutation: P1 exchanges A and D, P2 copies E over B; 21 snapshots, 2,100 rows, Frozen model-internal statistics can respond when input distribution or realised support changes, Harness window is the snapshot: the 100 rows of one timestep, Strict necessity of feature D after P2 begins; B becomes irrelevant, Sufficient feature pairs (Boolean XOR-style harness): AD persistent, CD and DE after P2, Frozen model accuracy decays 1.0 to 0.5 while refitted stays at 1.0 (+8 more)

### Community 21 - "JIT, Lean, TOC, Postponement"
Cohesion: 0.10
Nodes (29): Continuum of fulfilment strategies for high variety, Henry Ford mass production lesson, Mass Customization, Open pipeline systems, Drum-Buffer-Rope, Continuum of strategies for high variety and customization, Just-in-Time (JIT), Kanban (+21 more)

### Community 22 - "Data Visualisation and Tableau"
Cohesion: 0.22
Nodes (14): Picture superiority effect, Summary statistics vs visualization, Always visualize data first, Bar chart, Choosing a chart by analytic task, Chart types (bar, box, histogram, scatter, map, treemap, etc.), Histogram and box plot (distributions), Continuous vs discrete fields (+6 more)

### Community 23 - "Limitations, Future Work and Shadow Model"
Cohesion: 0.09
Nodes (26): Deployed model f0 fitted on window 0 and frozen; all deployment accuracy is f0's, Reliance movement is not a retraining trigger: signal marks a window for investigation, degradation justifies intervention, Discussion RQ2: nominal seven-window lead (about seven thousand instances), qualified by 0.0030 margin and single run, Window length trades timing resolution against estimate stability; lead at other lengths is unknown, Future work: relevance-preserving contrast stream where the boundary moves but relevant features do not, Future work: formal calibration with multiple-testing control and stated error rates, Future work: additional learner families without ensemble vote structure, Future work: independent streams under multiple seeds, timing reported as a distribution (+18 more)

### Community 24 - "Bluesky Engagement and Sentiment"
Cohesion: 0.38
Nodes (13): The Verge (brand), Wired (brand), Weekly Bluesky posting volume per brand (surge in 2026, Wired peaks ~170), Log1p likes/reposts/replies boxplots (heavy-tailed, Wired higher outliers), Posting volume by UTC hour (Verge peaks 16-18, Wired peaks 11 and 16-18), Day-of-week posting share heatmap (Verge Wed 18.5%, Wired Fri 18.4%, Sunday 8.9%), Share of posts with zero likes/reposts/replies (Verge 41% zero likes, Wired 55%), Engagement composition: likes ~72-77%, reposts, replies (+5 more)

### Community 25 - "Dissertation CI and Reproducibility"
Cohesion: 0.21
Nodes (13): Dissertation notebooks CI workflow, Sparse clone of vlosing/driftDatasets hyperplane benchmark, Canonical verification cell, Bootstrap-calibrated alarm bands (3 consecutive windows), DDM and ADWIN drift detectors, macOS vs Linux forest-derived value differences (OOB 0.8330 vs 0.8320), Rotating-hyperplane stream benchmark (200,000 instances), SHAP importance drift signal (refitted and frozen) (+5 more)

### Community 26 - "Forecasting and Inventory Lectures"
Cohesion: 0.09
Nodes (32): Exponential Smoothing, Forecast accuracy: MAD, MSE, MAPE, Forecasting, Holt's Method (double exponential smoothing), Holt-Winters Method, Moving Average, Time series: trend, seasonality, randomness, Regression / trend projection (+24 more)

### Community 27 - "Drift Types and Research Problem"
Cohesion: 0.40
Nodes (6): Concept drift, Hardest case: P(Y|X) moves while P(X) is stationary, so inputs carry no signature of the change, Problem: find a signal sensitive to P(Y|X), early, and as far as possible label-free, Virtual drift / covariate shift (P(X) changes), D3 discriminative drift detector (Gozuacik et al., 2019), Sequential KS drift test (dos Reis et al., 2016)

### Community 28 - "FBA Subscription Classifier"
Cohesion: 0.21
Nodes (12): Gaussian Naive Bayes pipeline from earlier run, main01.ipynb metrics summary (Random Forest led on F1), Selected Decision Tree pipeline (max_depth=5, min_samples_leaf=50), scikit-learn 1.7.2 pin for joblib files, Rubric trait: Exploration (20 marks, decision tree), Rubric trait: Model Evaluation (25 marks, 3+ classifiers, confusion matrices), Rubric trait: Model Implementation (5 marks, instructions for new test set), FBA coursework README (BUSI4371) (+4 more)

### Community 3 - "ML Workflow and Overfitting"
Cohesion: 0.05
Nodes (46): Bias-Variance Diagnosis, Definitions Cheat Sheet, Comparison Tables, train_test_split then GridSearchCV Order, Cross-validation, Learning Curves, Meta-parameter Tuning, Procedural vs Ordinary Overfitting (+38 more)

### Community 30 - "RQ3: Detectors and Negative Controls"
Cohesion: 0.11
Nodes (34): RQ3, ADWIN drift detector, DDM drift detector, ADWIN is the most conservative detector with cleanest controls, responding only once deterioration accumulated, DDM is instance-wise whereas SHAP needs a complete 1,000-instance window, so the tie is at the coarser granularity, Discussion RQ3: refitted SHAP and DDM tie at window 1, the floor of the measurable range; no earlier-detection claim, Error-based detectors are reactive and label-dependent, motivating model-derived signals, Layer two: performance monitoring on labels with DDM and ADWIN family detectors (+26 more)

### Community 33 - "Repository Guidance Docs"
Cohesion: 0.27
Nodes (10): Top-level coursework modules, Separate virtual environments per module, AGENTS.md repository guidance (Codex), CLAUDE.md repository guidance, GEMINI.md workspace overview, BUSI4370 CW2 Bluesky brand analytics pipeline, UoN Business Analytics README, BUSI4496 UK solar-panel supply-chain Mermaid maps (+2 more)

### Community 34 - "Vote Dominance and Calibration"
Cohesion: 0.13
Nodes (24): Base learner: random forest, 100 trees on benchmark and 300 trees on harness, Vote dominance is a cheap label-free diagnostic of input change, not a detector of conditional drift, Appendix B.4: baseline support is four vectors voted unanimously and correctly, so optimism gap is zero, In-sample dominance reference manufactures a first-window alarm on any stream and is superseded, Layer one: cheap label-free monitoring of inputs and model-internal diagnostics; silence is not evidence of validity, Benchmark null band from 100 bootstrap replicates of window 0, resampled with replacement and refitted, Out-of-bag mean dominance reference about 0.724 adopted over in-sample about 0.937, Proposed approach: early-warning signals from how a model distributes reliance across features (+16 more)

### Community 36 - "Solar PV Supply Chain Flowchart"
Cohesion: 0.20
Nodes (10): Cell and module manufacturing (ingot, wafer, cell, module), GB-Sol Cardiff (UK manufacturing), Global logistics (export, ocean freight, UK ports, customs), Information layer (demand, IoT, capacity, ERP, blockchain), Policy and sustainability (regulations, incentives, recycling, carbon, UN SDGs), Polysilicon supply bottleneck, Raw material extraction (silicon, copper, silver, glass/EVA, aluminium), Supply chain risks (ethical, long lead times, disruption, geopolitical) (+2 more)

### Community 37 - "Collaborative SC Planning"
Cohesion: 0.33
Nodes (6): Bullwhip Effect, Collaborative Planning, Forecasting and Replenishment (CPFR), SCOR model and performance measurement, Supply Chain Configurations, Vendor Managed Inventory (VMI), Supply chain partnerships

### Community 38 - "Forecasting Methods and Errors"
Cohesion: 0.44
Nodes (9): Simple exponential smoothing, MAD, MSE, MAPE error measures, Holt double exponential smoothing, Moving average forecast, Regression forecast, Forecasting problems, Forecasting solutions, Forecasting seminar slides (+1 more)

### Community 4 - "Churn Report and Pipeline (BUSI4373)"
Cohesion: 0.14
Nodes (23): save_features / save_labels functions, busi4373_cw_etl pipeline resource, sample_job daily job resource, LLM assistance declaration, Candidate classifiers (LR, DT, RF, HistGB), Churn definition (beta = 49 days), 30 engineered predictors (six groups, SQL on Databricks), FoodCorp loyalty-card dataset (ml34) (+15 more)

### Community 40 - "Lecture 2: Forecasting and Capacity"
Cohesion: 0.24
Nodes (6): Qualitative Forecasting Methods (economic indicators, expert judgement, Delphi etc.), Capacity, Design vs Effective Capacity, Utilisation, Forecasting for Operations Planning, Hierarchical Planning Model (HPP), Inventory Forms and Functions, ABC Classification of Inventory

### Community 41 - "MRP Lot Sizing Methods"
Cohesion: 0.39
Nodes (8): Least unit cost lot sizing, Silver-Meal lot sizing, Lot-for-lot planned order release, Materials Requirement Planning (MRP), Product structure diagram, OLDCO product Y MRP solution, OLDCO product Y MRP case, OLDCO product Y seminar solution

### Community 43 - "Observability Proposition and Contributions"
Cohesion: 0.17
Nodes (12): Contribution: enumerable Boolean setting to verify sufficiency, relevance and necessity against ground truth, Contribution: lead time against a measurable persistent degradation event, not an assumed onset, Contributions are methodological: no ingredient individually new, together applied under guaranteed stationary P(X), Contribution: observability proposition for frozen attribution and frozen vote dominance, Contribution: permutation negative control applied to proposed signals and baselines alike, Contribution: separate refitting as measurement from retraining as adaptation, Principal finding: what a statistic is computed from determines whether drift is observable through it, Two arms together: reliance can reorganise at constant accuracy, refitting exposes it, frozen statistics cannot (+4 more)

### Community 44 - "S4 Reliance Structure and MCR"
Cohesion: 0.13
Nodes (24): S4 is a validated proof of mechanism under exact ground truth, not a drift detector on benchmark data, Structure of adequate solutions reorganised while achievable accuracy did not move, Future work: sampled Rashomon sets on continuous data and formal MCR estimation, Baseline harness: six sufficient pairs AC AD AE BC BD BE, so no feature is irreplaceable, Exhaustive enumeration of all ten two-feature subsets; relevance and strict necessity defined from it, Harness: latent bits u and v give A=u, B=u, C=v, D=v, E=1-v; label Y = u XOR v (A XOR C), A perfect predictor exists at every timestep: refitted accuracy 1.00 while frozen decays to 0.50, Three known harness events: pairs contract 6 to 3, expand back to 6, then B irrelevant and D necessary at P2.01 (+16 more)

### Community 47 - "MRP and MPS Sample Questions"
Cohesion: 0.29
Nodes (9): Independent and dependent demand, MRP data challenges (MPS, BOM, inventory records), Bill of Materials (BOM), Capacity Requirements Plan (CRP), Cloud-based ERP, Enterprise Resource Planning (ERP), Master Production Schedule (MPS), Materials Requirements Planning (MRP) (+1 more)

### Community 48 - "TF-IDF and Vector Space Model"
Cohesion: 0.33
Nodes (6): Inverse Document Frequency, Term Frequency weighting (raw, log, sublinear, binary), Vector Space Model retrieval (cosine similarity ranking), IDF(W) = log[(M+1)/k] curve, Term frequency weight transformations chart, Vector space model diagram (query vs documents)

### Community 49 - "Aggregate Planning Strategies"
Cohesion: 0.29
Nodes (9): Aggregate Planning, Hierarchical Production Planning (HPP), Mathematical programming formulation of aggregate plan, Aggregate planning strategies: chase, level, mixed, Chase strategy, Hax & Meal (1975) hierarchical production planning, Level strategy, Aggregate planning worked example (+1 more)

### Community 5 - "ML Weeks 5-8: Temporal and Importance"
Cohesion: 0.07
Nodes (36): COALESCE and LEFT JOIN feature assembly, Feature construction with SQL, Reference date, SQL JOINs, Temporal features, Tumbling, expanding and sliding windows, Window functions (LAG, LEAD), All-relevant feature selection (+28 more)

### Community 50 - "Research Gap and Prior Work"
Cohesion: 0.32
Nodes (8): Research gap: early warning, frozen vs retrained, Rashomon/MCR unused, Prior work (Demsar and Bosnic, Fumagalli) operates on updated models, consistent with the refitted results, Research gap: early warning unaddressed, frozen versus refitted implicit, Rashomon structure unused, Streaming explanation drift detection (Demsar and Bosnic, 2018), Demsar and Bosnic (2018): detecting concept drift via streaming model explanation, Fumagalli et al. (2023): incremental permutation feature importance (iPFI) on streams, Lee et al. (2023): label-free SHAP Mahalanobis drift score against a reference set, Pawlicki, Kozik and Choras (2026): TreeSHAP can stay stable under drift that degrades performance

### Community 51 - "Dissertation Chapters and Conclusions"
Cohesion: 0.14
Nodes (22): RQ1, Conclusion: early warning is real but conditional; one measurement in a layered design, Discussion RQ1: the operative distinction is frozen explanation versus refitted measurement, not SHAP versus another measure, Input-distribution detectors (KS, D3) are blind to real concept drift under stationary P(X), No human participants or personal data; ethics approval not required (supervisor countersigned 22 June 2026), Layered monitoring: label-free diagnostics, error monitoring, periodic refitted reliance monitoring, Objective: interpret findings for monitoring practice as a diagnostic within a layered design, Objective: review concept-drift and explainability literatures to set the gap, baselines and metrics (+14 more)

### Community 54 - "Aggregate Planning Cases"
Cohesion: 0.43
Nodes (7): Aggregate planning, Aggregate unit, Minimum constant workforce strategy, Furniture company three-product aggregate case, Yog-to-go aggregate planning case (worksheet), Yog-to-go aggregate planning case, Yog-to-go solution walkthrough

### Community 55 - "SHAP Signals and Null Bands"
Cohesion: 0.11
Nodes (41): Hyperplane input distribution is uniform and stationary, so detection cannot be attributed to covariate shift, Frozen-model SHAP signal, Harness null band from baseline refits varying forest seed: SHAP 0.071, impurity 0.103 on a scale with maximum two, Bootstrap null-band and persistence alarm rule, Real concept drift (P(y|X) changes), Refitted SHAP importance departure signal, Deployed forest misclassifies 51,557 of 199,000 post-deployment instances (error rate 0.259), Refitted impurity departs 0.059 at first mutation step, inside band 0.103, so it correctly does not fire (+33 more)

### Community 56 - "Churn Model Design (BUSI4373)"
Cohesion: 0.67
Nodes (3): 49-day inactivity churn label with sensitivity analysis, Out-of-time train/validation/test split, BUSI4373 Databricks customer churn model

### Community 58 - "K-Means Selection Plots"
Cohesion: 0.50
Nodes (4): K-means inertia, Silhouette score metric, Elbow method plot, inertia vs k (2-10), Silhouette score plot vs k (2-10), highest at k=2, minimum at k=6

### Community 59 - "Bagging vs Boosting"
Cohesion: 0.67
Nodes (4): Bagging (parallel ensemble), Boosting (sequential ensemble), Single classifier (single iteration), Single classifier vs bagging vs boosting diagram

### Community 6 - "Relational Databases and SQL"
Cohesion: 0.10
Nodes (35): ACID properties (atomicity, consistency, isolation, durability), Relationship cardinality (1..1, 0..*), Data redundancy, Entity types, occurrences and relations, Database design process (entities, relationships, normalization), Normalization, Primary and foreign keys, Update, insert and delete anomalies (+27 more)

### Community 61 - "Blockchain in Supply Chains"
Cohesion: 0.83
Nodes (3): Blockchain technology, Distributed ledger and consensus, Supply chain traceability

### Community 63 - "MRP Process and Assumptions"
Cohesion: 0.70
Nodes (4): Capacity constraints in MRP, Lot-sizing, MRP assumptions, MRP process and time-phased requirements

### Community 66 - "Chase Strategy Q&A"
Cohesion: 1.00
Nodes (3): Chase aggregate planning strategy, Zero-inventory aggregate planning strategy, Student question: zero inventory vs chase strategy (2024/25 exam S.B Q2b)

### Community 7 - "Supply Chain Fundamentals"
Cohesion: 0.09
Nodes (24): Module Assembly Plants, Planning, Forecasting & Coordination, Polysilicon Producers (China ~80% share), Risk Management (multi-sourcing, buffer inventory), Sustainability, Ethics & Compliance, UK Solar Panel Supply Chain Map, UK Solar Supply Chain (importers to end users), GB-Sol UK local manufacturing (+16 more)

### Community 8 - "Lecture 3: MRP and ERP"
Cohesion: 0.17
Nodes (13): Digital Technologies & Planning Systems (AI, ERP, Blockchain, IoT, APS, MRP), Blockchain solutions, Module Review and Exam Guidance, Digitalisation of Supply Chains, Aggregate Planning, Independent vs Dependent Demand, Sales & Operations Planning (S&OP), BOM and inventory records data accuracy (+5 more)

### Community 87 - "Evolution of Operations Planning"
Cohesion: 0.83
Nodes (3): Shop floor control, Supply Chain Planning (SCP), Olhager (2013) Evolution of operations planning and control

### Community 9 - "ML Exam Notes: Causality and Importance"
Cohesion: 0.08
Nodes (43): A/B Test Prerequisites, ATE vs ATT, Boruta, Causal Inference, Feature Importance and Selection, Hold-out Feature Rebuild, Model Class Reliance (MCR), Permutation Importance (MDA) (+35 more)

## Ambiguous Edges - Review These
- `Churn Prediction for FoodCorp Technical Report` → `busi4373_cw Databricks bundle README (default-python)`  [AMBIGUOUS]
  Machine-Learning-and-Predictive-Analytics/BUSI4373_CW_databricks/README.md · relation: conceptually_related_to

## Knowledge Gaps
- **233 isolated node(s):** `author`, `description`, `doc`, `keywords`, `license` (+228 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **14 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What is the exact relationship between `Churn Prediction for FoodCorp Technical Report` and `busi4373_cw Databricks bundle README (default-python)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **Why does `Model Class Reliance (MCR)` connect `S4 Reliance Structure and MCR` to `Vote Dominance and Calibration`, `ML Exam Notes: Causality and Importance`, `Dissertation Chapters and Conclusions`, `Boolean Harness Results`, `RQ3: Detectors and Negative Controls`?**
  _High betweenness centrality (0.113) - this node is a cross-community bridge._
- **Why does `Model Class Reliance (MCR)` connect `ML Exam Notes: Causality and Importance` to `S4 Reliance Structure and MCR`?**
  _High betweenness centrality (0.109) - this node is a cross-community bridge._
- **Why does `Feature Importance and Selection` connect `ML Exam Notes: Causality and Importance` to `ML Exam Checklists and Pitfalls`?**
  _High betweenness centrality (0.083) - this node is a cross-community bridge._
- **Are the 9 inferred relationships involving `Final Dissertation: Identifying feature drift using variable importance and MCR` (e.g. with `Chapter 1 Introduction (DRAFT)` and `Chapter 1 Introduction (UPDATED)`) actually correct?**
  _`Final Dissertation: Identifying feature drift using variable importance and MCR` has 9 INFERRED edges - model-reasoned connections that need verification._
- **Are the 11 inferred relationships involving `Refitted SHAP importance departure signal` (e.g. with `Preliminary finding: frozen vs refitted importance` and `Layer three: periodic refitted reliance monitoring with a shadow model, flagging features that moved`) actually correct?**
  _`Refitted SHAP importance departure signal` has 11 INFERRED edges - model-reasoned connections that need verification._
- **Are the 10 inferred relationships involving `Rotating hyperplane benchmark (200,000 x 10)` (e.g. with `Fig 3.12: Mean vote dominance calibration, in-sample vs out-of-bag reference` and `Fig 4.3 Frozen deployed-model accuracy over 200 windows with alarms`) actually correct?**
  _`Rotating hyperplane benchmark (200,000 x 10)` has 10 INFERRED edges - model-reasoned connections that need verification._