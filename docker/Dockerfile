ARG VLLM_VERSION

FROM vllm/vllm-openai:$VLLM_VERSION

WORKDIR /workspace/

COPY ./entrypoint.sh .

RUN chmod +x entrypoint.sh

COPY ./tool_chat_template_gemma3_pythonic.jinja ./gemma_chat_template.jinja

ENTRYPOINT ["/workspace/entrypoint.sh"]
