# BCsubtypes

File in BOX: https://baylor.box.com/s/yy9yjhgqr3i67tts1sjufpm0k5b081di

# Load libraries
library(tidyverse)

# Load EMT scores
emt_data <- read_csv("EMT_scores.csv")

# Boxplot of EMT scores by cancer subtype
ggplot(emt_data, aes(x = PAM50_mRNA_nature2012, y = EMT_score, fill = PAM50_mRNA_nature2012)) +
  geom_boxplot() +
  theme_minimal() +
  labs(title = "EMT Score by Cancer Subtype", x = "Cancer Subtype", y = "EMT Score") +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

# Density plot
ggplot(emt_data, aes(x = EMT_score, fill = PAM50_mRNA_nature2012)) +
  geom_density(alpha = 0.5) +
  theme_minimal() +
  labs(title = "EMT Score Density by Cancer Subtype", x = "EMT Score", y = "Density")
``
